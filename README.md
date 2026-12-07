# Caderninho

Gerenciador minimalista de tarefas, hábitos e metas, com visual de caderno desenhado à mão. PWA (funciona offline e pode ser instalado).

Sem build: é só HTML/CSS/JS. Para publicar, ative o GitHub Pages (Settings → Pages → branch → `/ (root)`).
Os dados ficam no `localStorage` do navegador. Ao mudar arquivos, aumente `VERSION` em `sw.js`.

`Caderninho.html` é uma versão em arquivo único (fontes embutidas), útil para abrir direto no celular; ela não instala como PWA.
Backup: na aba Ideias há os botões exportar/importar (JSON).
