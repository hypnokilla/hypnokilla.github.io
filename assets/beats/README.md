# Beats HYPNOKILLA

Coloque os arquivos de áudio nesta pasta e cadastre as faixas em `data/musica.json`. O JSON já traz dois exemplos de caminho: MP3 e WAV. A página só mostra cada faixa depois que o arquivo correspondente existe e o navegador confirma que consegue reproduzi-lo.

Exemplo de cadastro:

```json
{
  "musicas": [
    {
      "titulo": "Instrumental 001",
      "audio": "assets/beats/001.mp3",
      "produtor": "Nome do produtor",
      "linkBeat": "https://exemplo.com/beat-original",
      "licenca": "FREE"
    },
    {
      "titulo": "Instrumental 002",
      "audio": "assets/beats/002.wav",
      "produtor": "Nome do produtor",
      "linkBeat": "https://exemplo.com/beat-original",
      "licenca": "FREE"
    }
  ]
}
```

Use caminhos relativos ao site em `audio`, como `assets/beats/001.mp3` ou `assets/beats/002.wav`. `linkBeat` deve apontar para a publicação original ou para o produtor, para que as pessoas possam dar crédito e apoio. Substitua os nomes e links de exemplo pelos dados reais.
