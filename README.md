# Escala de Comandante de Socorro · 3º GBM

Site estático (GitHub Pages) com Firebase (Authentication + Firestore).

## Configuração (uma vez)
1. `firebase-config.js`: cole o bloco `firebaseConfig` do console do Firebase.
2. Firebase Console > Authentication: ative **E-mail/senha** e crie o login do escalante.
3. Firebase Console > Authentication > Configurações > Domínios autorizados: adicione o domínio do GitHub Pages (ex.: `usuario.github.io`).
4. Firebase Console > Firestore > Regras: cole `firestore.rules`, trocando `EMAIL_DO_ESCALANTE` pelo e-mail do login do escalante, e publique.
5. Entre no site com o login do escalante. Em **Regras e datas > Importar dados**, envie o arquivo `.json` exportado da versão anterior (não fica neste repositório).

## Perfis
- **Escalante**: o primeiro login com o e-mail definido nas regras. Gera e publica a escala, homologa trocas, confirma afastamentos e cria o acesso dos oficiais (aba Oficiais).
- **Oficial**: recebe e-mail e senha provisória, troca a senha no primeiro acesso e confere os dados. Vê escalas publicadas, espelho e afastamentos; pede e aprova trocas; informa afastamentos com anexo; baixa PDFs.

Os dados ficam no Firestore, protegidos pelas regras. Este repositório guarda só o código.
