# Calculadora estatística

App instalável (PWA) para estatística descritiva, correlação e regressão linear, e distribuição normal. Funciona no navegador, no celular e no computador, inclusive sem internet depois de instalado.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | O app inteiro (tela, cálculos e gráficos) |
| `manifest.webmanifest` | Nome, cores e ícones do app instalado |
| `sw.js` | Guarda o app para funcionar sem internet |
| Arquivos `.png` | Ícones do app |

## Publicar no GitHub Pages

1. Entre em github.com e clique em **New repository**. Dê um nome (por exemplo `calculadora-estatistica`), deixe **Public** e clique em **Create repository**.
2. Na página do repositório, clique em **uploading an existing file**.
3. Arraste **todos** os 8 arquivos desta pasta e clique em **Commit changes**.
4. Vá em **Settings → Pages**. Em **Source**, escolha **Deploy from a branch**, branch **main**, pasta **/ (root)**, e clique em **Save**.
5. Em um ou dois minutos o endereço aparece no topo dessa página: `https://SEU-USUARIO.github.io/calculadora-estatistica/`

## Instalar o app

- **Android (Chrome):** abra o endereço, toque no menu ⋮ → **Instalar app**.
- **iPhone (Safari):** botão Compartilhar → **Adicionar à Tela de Início**.
- **Windows/Mac (Chrome ou Edge):** clique no ícone de instalar na barra de endereço.

## Atualizar

Envie os arquivos alterados pelo mesmo botão **Add file → Upload files**. Ao mudar algum arquivo, aumente a versão em `sw.js` (`calc-estat-v1` → `calc-estat-v2`) para quem já instalou receber a atualização.
