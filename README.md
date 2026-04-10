# ClipMaker

Transforme seus vídeos em momentos virais com Inteligência Artificial.

## O que é?

O ClipMaker é uma aplicação web que usa IA para analisar seus vídeos e automaticamente encontrar os momentos mais envolventes - aqueles com maior potencial de viralizar nas redes sociais.

## Como funciona?

1. **Upload do vídeo** - Envie seu vídeo para o Cloudinary
2. **Transcrição automática** - O Cloudinary transcreve o áudio do vídeo
3. **Análise com IA** - O Google Gemini analisa a transcrição e identifica o segmento mais interesante (30-60 segundos)
4. **Resultado** - Você recebe o clipe pronto com o momento viral

## Tecnologias

- **Frontend**: HTML, Tailwind CSS, GSAP (animações)
- **Backend**: Cloudinary (upload + transcrição), Google Gemini (IA)
- **Ícones**: Lucide

## Configuração

1. Clone o repositório
2. Copie `config.example.js` para `config.js`
3. Configure suas credenciais:

```javascript
const CONFIG = {
    cloudName: 'seu_cloud_name',
    uploadPreset: 'seu_upload_preset',
};
```

4. Obtainha sua API Key do Google Gemini em [Google AI Studio](https://makersuite.google.com/app/apikey)

## Uso

1. Abra `index.html` no navegador
2. Cole sua API Key do Gemini
3. Arraste ou selecione seu vídeo
4. Aguarde a análise da IA
5. Receba seu momento viral automaticamente

## Requisitos do vídeo

- Formatos: MP4, MOV, AVI
- Tamanho máximo: 500MB

## Limites

- Segmento retornado: entre 30 e 60 segundos
- Modelo IA: Gemini 3 Flash Preview

## Licença

MIT