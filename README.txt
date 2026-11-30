RETROSPECTIVA ESCOLAR — COMO USAR

1. Abra a pasta do projeto no VSCode.dev ou no VS Code.
2. Abra o arquivo index.html para visualizar a estrutura.
3. Para testar rapidamente, abra index.html no navegador. Também pode usar a extensão Live Server no VS Code, se já tiver.
4. Para adicionar fotos:
   - Coloque os arquivos de imagem dentro de assets/fotos/
   - No index.html, localize o espaço de foto correspondente.
   - Substitua o bloco <div class="foto-vazia">...</div> por:
     <img src="assets/fotos/nome-da-foto.jpg" alt="Descrição da foto">
   - Se fizer isso, adicione ao css/style.css:
     .foto-vazia img { width: 100%; height: 100%; object-fit: cover; border-radius: 7px; }

5. Para editar as 17 redações, abra js/script.js e altere os campos titulo e descricao.
6. Para publicar no GitHub:
   - Crie um repositório e envie todos os arquivos mantendo as pastas.
   - No GitHub, entre em Settings > Pages.
   - Em Build and deployment, escolha Deploy from a branch.
   - Selecione a branch main e a pasta / (root), depois salve.
   - Aguarde o GitHub Pages publicar o site.

Estrutura:
index.html
css/style.css
js/script.js
assets/fotos/

O projeto usa HTML, CSS e JavaScript puros, sem instalação de dependências.
