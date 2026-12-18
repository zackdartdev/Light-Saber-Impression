# Estudo de luz com CSS

Um único elemento desenha a lâmina. O centro branco vem do fundo e quatro sombras ciano formam o brilho.

## No terminal

Na raiz do repositório, execute os comandos abaixo.

```sh
# Python 3 · Ctrl+C encerra o servidor
python -m http.server 8000 --bind 127.0.0.1 --directory "lightsaber/public"
```

## Notas de desenvolvimento

Abra [a página local](http://127.0.0.1:8000/teste.html). Em `assets/style/style.css`, desative primeiro a sombra de 100 px e depois a de 5 px. A primeira espalha a luz pelo fundo. A segunda define o contorno. Teste também em 360 px de largura, porque a lâmina tem largura fixa de 400 px.
