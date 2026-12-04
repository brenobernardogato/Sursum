# Sursum

Aplicativo católico para jovens. Este repositório já está pronto: o GitHub compila o APK sozinho e o site de apresentação fica na pasta `docs`.

## Passo a passo

1. **Crie uma conta** em github.com e um **repositório público** novo (por exemplo, `sursum`).
2. **Envie todos os arquivos** deste zip para o repositório (botão *Add file > Upload files*). Atenção: a pasta `.github` começa com ponto e pode ficar escondida no seu computador. Se ela não subir, crie o arquivo manualmente: *Add file > Create new file*, digite o nome `.github/workflows/gerar-apk.yml` e cole o conteúdo do arquivo `gerar-apk.yml` do zip.
3. Em **Settings > Actions > General > Workflow permissions**, marque **Read and write permissions** e salve.
4. Abra a aba **Actions**, escolha **Gerar APK** e toque em **Run workflow**. Leva cerca de 10 minutos. (Depois, ele roda sozinho a cada alteração do app.)
5. Quando terminar, a aba **Releases** terá o arquivo **sursum.apk**. Baixe e instale no Android.
6. Para o **site**: **Settings > Pages**, em *Branch* escolha `main` e a pasta `/docs`, e salve. Em 1 ou 2 minutos o site abre em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`. O botão de download aponta sozinho para o APK mais recente.

## Vídeos dos padres

Edite o arquivo `docs/videos.json` direto no GitHub (ícone do lápis). Use o modelo de `docs/videos.exemplo.json`: cada vídeo tem título, nome do padre e o link no formato de incorporação do YouTube (`https://www.youtube.com/embed/CODIGO`). Em um ou dois minutos, os vídeos aparecem no app, sem precisar gerar outro APK. O campo `perfil` é opcional e escolhe para quem o vídeo é indicado (`novo`, `volta`, `berco`, `prot`).

## Observações

- A chave de assinatura do APK está em `signing/sursum.p12`. Ela mantém as atualizações compatíveis. Como o repositório é público, para uma publicação na Google Play é recomendado criar uma chave própria e guardá-la em segredo.
- Se a compilação falhar, abra a execução em **Actions**, copie a mensagem de erro e envie para quem está ajudando você.
