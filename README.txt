NBB 3D CARREIRA 2.0 — PROJETO ANDROID

Este pacote contém o projeto Android e um workflow do GitHub Actions para compilar o APK na nuvem.

COMO USAR PELO CELULAR:
1. Extraia este ZIP no celular.
2. Crie um repositório no GitHub.
3. Envie a pasta NBB3DCarreira2 para a raiz do repositório, mantendo a estrutura de pastas.
4. Envie também a pasta .github (ela contém o workflow de compilação).
5. Abra a aba Actions do repositório.
6. Se aparecer um aviso para habilitar Actions, habilite.
7. Abra "Gerar APK Android" e toque em "Run workflow" (ou aguarde a compilação automática após enviar os arquivos).
8. Quando terminar, abra a execução concluída, desça até Artifacts e baixe "NBB-3D-Carreira-APK".
9. Extraia o ZIP baixado e instale app-debug.apk.

IMPORTANTE:
- O resultado da compilação é um APK de depuração para testes.
- O protótipo usa Three.js por CDN e precisa de internet para carregar a biblioteca 3D.
- A carreira é salva localmente no dispositivo via localStorage.
- Se o GitHub não permitir enviar pastas pelo navegador do celular, use a opção de site para computador ou um gerenciador de arquivos que permita selecionar e enviar vários arquivos preservando as pastas.
