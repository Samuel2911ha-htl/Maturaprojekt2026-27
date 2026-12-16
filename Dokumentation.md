# Dokumentation



## KI Modul

Mit OpenRouter kann leicht ein beliebiges KI-Modell verwendet werden. Das 
dots-studio/dots-3-note-preview

## Text-to-Speech

Es wird im VS Code gearbeitet. Hier wird ein Python script erstellt um Text-to-Speech für Reachy zu ermöglichen.



```python
import asyncio
import edge_tts
import pygame
from openai import AsyncOpenAI

client = AsyncOpenAI(
    base_url="https://openrouter.ai/api/v1",
    api_key="HIER_API_KEY_EINTRAGEN", 
)

def clean_text_for_speech(text):
    text = emoji.replace_emoji(text, replace='')
    text = re.sub(r'[*#_~`]', '', text)
    text = re.sub(r'\s+', ' ', text).strip()
    return text

async def background_audio_player(queue):
    pygame.mixer.init()
    counter = 0
    
    while True:
        sentence = await queue.get() 
        if sentence is None: 
            break
            
        filename = f"reachy_satz_{counter}.mp3"
        communicate = edge_tts.Communicate(sentence, "de-DE-KillianNeural")
        await communicate.save(filename)
        
        while pygame.mixer.music.get_busy():
            await asyncio.sleep(0.1) 
            
        pygame.mixer.music.load(filename)
        pygame.mixer.music.play()
        
        counter += 1
        queue.task_done()
        
    while pygame.mixer.music.get_busy():
        await asyncio.sleep(0.1)
    pygame.mixer.quit()

async def chat_and_stream(user_text):
    sentence_queue = asyncio.Queue()
    audio_task = asyncio.create_task(background_audio_player(sentence_queue))
    
    print("\nReachy denkt nach...")
    
    response = await client.chat.completions.create(
        model="dots-studio/dots-3-note-preview:free", 
        messages=[
            {"role": "system", "content": "Du bist Reachy, ein Messe-Roboter der HTL Braunau. Antworte AUSSCHLIESSLICH in reinem Text. Verwende NIEMALS Emojis, Sternchen, Hashtags, Markdown oder andere Sonderzeichen."},
            {"role": "user", "content": user_text}
        ],
        stream=True
    )
    
    current_sentence = ""
    
    async for chunk in response:
        if chunk.choices[0].delta.content:
            text_part = chunk.choices[0].delta.content
            print(text_part, end="", flush=True) 
            current_sentence += text_part
            
            if any(punct in text_part for punct in [".", "!", "?", "\n"]):
                raw_sentence = current_sentence.strip()
                
                if len(raw_sentence) > 15:
                    if re.search(r'[a-zA-Z0-9äöüÄÖÜß]', raw_sentence):
                        await sentence_queue.put(raw_sentence) 
                    current_sentence = "" 
                
    if current_sentence.strip():
        if re.search(r'[a-zA-Z0-9äöüÄÖÜß]', current_sentence):
            await sentence_queue.put(current_sentence.strip())
        
    await sentence_queue.put(None)
    await audio_task
    print("\n[Fertig gesprochen]")

async def main():
    print("=== Reachy Mini Voice-Loop gestartet ===")
    while True:
        user_input = input("\nDu: (Schreibe etwas oder 'exit'): ")
        
        if user_input.lower() == 'exit':
            print("Reachy wird heruntergefahren...")
            break
            
        if user_input.strip():
            await chat_and_stream(user_input)

if __name__ == "__main__":
    asyncio.run(main())
```

Um das Script anschließend ausführen zu können wurde noch eine virtual environment benötigt. In diesem wird nun eine Text-to-Speech Bibliothek runtergeladen die im Script für das umwandeln des Textes in Audio ermöglicht.

Im VS Code Terminal
```py
uv venv
.\.venv\Scripts\activate
uv pip install edge-tts openai pygame
python reachy_brain.py
```

### 1. Problem

Da die KI gerne mit Emojis und Markdown Formatierungen arbeitet, stört das den Output der Antworten. Emojis werden vorgelesen und die Markdown Formatierung ausgesprochen.
Um ihm das zu verbieten wurde eine Funktion eingebaut und zwei dafür benötigte Bibliotheken eingebunden.
```py
import re
import emoji

# Text-Filter für saubere Aussprache
def clean_text_for_speech(text):
    """Entfernt Emojis und Markdown-Syntax absolut zuverlässig."""
    text = emoji.replace_emoji(text, replace='')
    
    stoerzeichen = ['*', '#', '_', '~', '`', '"', "'", "[", "]", "(", ")"]
    for zeichen in stoerzeichen:
        text = text.replace(zeichen, '')
        
    text = re.sub(r'\s+', ' ', text).strip()
    return text
```

### 2. Problem

Microsoft hat seine Sicherheitseinstellungen verschärft, aufgrund dessen kann nicht mehr so darauf zugegriffen werden wir zuvor. Im Script wird nun `gTTS` benutzt, die Google Version.

Statt dem alten edgte-tts,
```py
import edge_tts

 communicate = edge_tts.Communicate(sentence, "de-DE-KillianNeural")
 await communicate.save(filename)
```

wird nun gTTS verwendet.
```py
from gtts import gTTS

# NEU: Wir nutzen Google TTS
        tts = gTTS(text=sentence, lang='de')
        # Da Google synchron speichert, lagern wir das in einen Hintergrund-Thread aus, 
        # damit der Stream nicht ins Stocken gerät:
        await asyncio.to_thread(tts.save, filename)
```


## Speech-to-Text

Damit man nicht mehr nur über Tastatur mit Reachy kommunizieren muss, muss ein Speech-to-Text Modul eingebaut werden. Hierfür wird der bestehende `reachy_brain` Code erweitert.

Für die Spracherkennung wird `speech_recognition` verwendet, eine weitere Pythonbibliothek.

```py
import asyncio
import re
import emoji
from gtts import gTTS
import pygame
import speech_recognition as sr
from openai import AsyncOpenAI # WICHTIG: Wir nutzen jetzt die asynchrone OpenAI-Klasse!

# 1. Asynchroner Client für OpenRouter
client = AsyncOpenAI(
    base_url="https://openrouter.ai/api/v1",
    api_key="HIER_API_KEY_EINTRAGEN", 
)

def clean_text_for_speech(text):
    """Entfernt Emojis und Markdown-Syntax absolut zuverlässig."""
    # 1. Emojis löschen
    text = emoji.replace_emoji(text, replace='')
    
    # 2. Alle Markdown- und Sonderzeichen explizit durch Nichts ersetzen
    stoerzeichen = ['*', '#', '_', '~', '`', '"', "'", "[", "]", "(", ")"]
    for zeichen in stoerzeichen:
        text = text.replace(zeichen, '')
        
    # 3. Überflüssige Leerzeichen säubern
    text = re.sub(r'\s+', ' ', text).strip()
    return text

# Diese Funktion läuft im Hintergrund: Sie fischt fertige Sätze aus dem Eimer und liest sie vor
async def background_audio_player(queue):
    pygame.mixer.init()
    counter = 0
    
    while True:
        sentence = await queue.get() # Wartet, bis ein Satz im Eimer landet
        
        if sentence is None: # Ein leeres Signal bedeutet: Der Text ist komplett fertig
            break
            
        filename = f"reachy_satz_{counter}.mp3"
        
        # NEU: Wir nutzen Google TTS
        tts = gTTS(text=sentence, lang='de')
        # Da Google synchron speichert, lagern wir das in einen Hintergrund-Thread aus, 
        # damit der Stream nicht ins Stocken gerät:
        await asyncio.to_thread(tts.save, filename)
        
        # Wenn gerade noch ein vorheriger Satz gesprochen wird, warten wir kurz
        while pygame.mixer.music.get_busy():
            await asyncio.sleep(0.1) # Das blockiert den Code nicht!
            
        # Den neuen Satz abspielen
        pygame.mixer.music.load(filename)
        pygame.mixer.music.play()
        
        counter += 1
        queue.task_done()
        
    # Am Ende noch warten, bis der allerletzte Satz wirklich fertig geredet ist
    while pygame.mixer.music.get_busy():
        await asyncio.sleep(0.1)
    pygame.mixer.quit()


# Diese Funktion holt den Text Wort für Wort von der KI
async def chat_and_stream(user_text):
    # Der "Eimer", in den wir die fertigen Sätze werfen
    sentence_queue = asyncio.Queue()
    
    # Wir starten den Audio-Player im Hintergrund (er wartet nun auf Sätze)
    audio_task = asyncio.create_task(background_audio_player(sentence_queue))
    
    print("\nReachy denkt nach...")
    print("Antwort: ", end="", flush=True)
    
    # stream=True ist der wichtigste Befehl hier!
    response = await client.chat.completions.create(
        model="dots-studio/dots-3-note-preview:free", # Hier beliebiges Modell einfügen
        messages=[
            {"role": "system", "content": "Du bist Reachy, ein freundlicher Messe-Roboter der HTL Braunau. Erkläre Dinge verständlich, aber präzise. Antworte AUSSCHLIESSLICH in reinem Text. Verwende NIEMALS Emojis, Sternchen, Hashtags, Markdown oder andere Sonderzeichen."},
            {"role": "user", "content": user_text}
        ],
        stream=True
    )
    
    current_sentence = ""
    
    # Wir lesen die Antwort der KI Wort für Wort live ein
    async for chunk in response:
        if chunk.choices[0].delta.content:
            text_part = chunk.choices[0].delta.content
            print(text_part, end="", flush=True) # Text live in der Konsole mitlesen
            current_sentence += text_part
            
            # Wir suchen nach dem ersten Satzzeichen und trennen den Satz genau DORT ab
            while True:
                punct_idx = -1
                for i, char in enumerate(current_sentence):
                    if char in [".", "!", "?"]:
                        punct_idx = i
                        break
                
                if punct_idx != -1:
                    # Satz geht exakt bis zum Satzzeichen
                    raw_sentence = current_sentence[:punct_idx+1].strip()
                    
                    if raw_sentence:
                        # NEU: Text säubern!
                        clean_sentence = clean_text_for_speech(raw_sentence)
                        
                        # Wir drucken es zur Kontrolle in die Konsole
                        print(f"\n[Sende Audio]: '{clean_sentence}'")
                        
                        # Nur in den Eimer werfen, wenn nach dem Säubern noch Text da ist
                        if clean_sentence and re.search(r'[a-zA-Z0-9äöüÄÖÜß]', clean_sentence):
                            await sentence_queue.put(clean_sentence)
                    
                    # Der Rest (das "eine Wort zu viel") bleibt für den nächsten Satz im Puffer!
                    current_sentence = current_sentence[punct_idx+1:]
                else:
                    break # Kein Satzzeichen mehr da, weiter Text sammeln
                
    # Falls die KI am Ende keinen Punkt gesetzt hat, den Rest noch senden
    if current_sentence.strip():
        final_clean = clean_text_for_speech(current_sentence.strip())
        if final_clean and re.search(r'[a-zA-Z0-9äöüÄÖÜß]', final_clean):
            await sentence_queue.put(final_clean)
            
    # Dem Audio-Player das Signal geben, dass nichts mehr kommt
    await sentence_queue.put(None)
    
    # Warten, bis der Hintergrund-Player den kompletten Text gesprochen hat, bevor das Skript weitergeht
    await audio_task
    print("\n[Fertig gesprochen]")

def listen_to_microphone():
    recognizer = sr.Recognizer()
    
    # HIER DIE ID DEINES REACHY-MIKROFONS EINTRAGEN! (z.B. device_index=2)
    with sr.Microphone(device_index=2) as source:
        print("\n" + "="*50)
        print("🎤 [REACHY HÖRT ZU] - Bitte sprechen...")
        print("="*50)
        
        recognizer.adjust_for_ambient_noise(source, duration=0.5)
        
        try:
            audio = recognizer.listen(source, timeout=10, phrase_time_limit=15)
            print("⏳ [Übersetze Sprache in Text...]")
            
            text = recognizer.recognize_google(audio, language="de-AT")
            print(f"🗣️  Erkannt: '{text}'")
            return text
            
        except sr.WaitTimeoutError:
            print("Keine Sprache erkannt.")
            return None
        except sr.UnknownValueError:
            print("Ich habe das leider nicht verstanden.")
            return None
        except sr.RequestError:
            print("Fehler bei der Spracherkennung (Internetverbindung prüfen).")
            return None


# Die Hauptschleife bleibt sauber
async def main():
    print("=== Reachy Mini Voice-Loop gestartet ===")
    while True:
        # Programm wartet, bis gesprochen wird
        user_input = await asyncio.to_thread(listen_to_microphone)
        
        if user_input:
            # Falls man das Skript per Sprachbefehl beenden will
            if "beenden" in user_input.lower() or "tschüss" in user_input.lower():
                print("Reachy wird heruntergefahren...")
                break
                
            await chat_and_stream(user_input)

if __name__ == "__main__":
    asyncio.run(main())
```

# Reachy Mini

## Installation der App

Die App kann für den Desktop runtergealden werden
```
https://pollen-robotics.com/reachy-mini/getting-started/
```

Oder über die Shell mit phyton runtergeladen werden, hierzu muss nur diese Anleitung befolgt werden
```
https://huggingface.co/docs/reachy_mini/SDK/installation
```
