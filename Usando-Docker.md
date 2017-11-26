Se você quer utilizar Docker para criar seu projeto. Siga os passos:

`docker run --rm -it -v $(pwd):/srv/jekyll jekyll/jekyll jekyll new nome_projeto`

`cd nome_projeto`

`touch docker-compose.yml`

Edite o `docker-compose.yml` e cole o conteúdo abaixo:

```docker
version: '3'

services:
  site:
    command: jekyll serve
    image: jekyll/jekyll:latest
    volumes:
      - .:/srv/jekyll
      - ./vendor/bundle:/usr/local/bundle
    ports:
      - 4000:4000
      - 35729:35729
      - 3000:3000
      -   80:4000
```

Após isso, pode seguir com os passos de instalação do tema.