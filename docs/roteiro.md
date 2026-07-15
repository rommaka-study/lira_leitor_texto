https://www.hashtagtreinamentos.com/leitor-de-textos-em-python

pip install gtts

from gtts import gTTS

texto = "Siga a Hashtag no YouTube e no Instagram para não perder nada"

documentação da gTTS.

lingua = "pt"

tts = gTTS(texto, lang=lingua)

tts = gTTS(texto, lang=lingua, tld="com.br")

tts.save("audio.mp3")

--------------------------------

from gtts import gTTS

texto = "Siga a Hashtag no YouTube e no Instagram para não perder nada"
lingua= "pt"

tts = gTTS(texto, lang=lingua)
tts.save("audio.mp3")

----------------------------------

from gtts import gTTS

texto = "Siga a Hashtag no YouTube e no Instagram para não perder nada"
lingua = "pt"

tts = gTTS(texto, lang=lingua)
tts.save("audio.mp3")

import os
os.system('ffplay audio.mp3')

--------------------------------------
from gtts import gTTS

texto = "Siga a Hashtag no YouTube e no Instagram para não perder nada"
lingua = "pt"

tts = gTTS(texto, lang=lingua)
tts.save("audio.mp3")

import os
os.system('ffplay -autoexit -nodisp audio.mp3')