# tamil-ai-voice-broadcast
Tamil AI Voice Broadcast for 100 people
app.py.
import gradio as gr
from gtts import gTTS

def create_voice(text):
    if not text.strip():
        return None

    tts = gTTS(text=text, lang="ta")
    tts.save("tamil_voice.mp3")
    return "tamil_voice.mp3"

demo = gr.Interface(
    fn=create_voice,
    inputs=gr.Textbox(label="தமிழில் தகவல் எழுதுங்கள்"),
    outputs=gr.Audio(type="filepath"),
    title="Tamil AI Voice Generator"
)

demo.launch()
