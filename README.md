# Site PAXMAQ Engenharia e Serviços

Site estático (HTML + CSS + JS, sem build). Publicado automaticamente a cada alteração no ramo `main`.

## Estrutura
- `index.html` — página inteira. Os projetos ficam na lista `const P=[...]` no final do arquivo
  (um objeto por projeto: título, categoria, imagens na ordem modelo 3D → simulação → fabricação/uso, requisitos, solução, etapas).
- `img/` — imagens do site (JPG 4:3 para projetos, 3:4 para fotos de campo) e `logo.png`.

## Publicação
Netlify ou Cloudflare Pages ligado a este repositório, sem comando de build, pasta de publicação: raiz (`/`).
