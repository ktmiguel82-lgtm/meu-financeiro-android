# Meu Financeiro (Android)

Aplicativo Android nativo em Java, com armazenamento local SQLite e interface sem dependências externas.

## Funcionalidades incluídas nesta versão-base
- Cadastro rápido de entrada e saída com apenas o valor e o tipo.
- Data e hora automáticas.
- Saldo e totais de entradas/saídas do mês corrente.
- Tema escuro/claro, com preferência salva.
- Extrato de movimentações.
- Central de lançamentos pendentes de detalhamento.
- Detalhamento posterior com categoria, descrição e comentário.
- Resumo de despesas por categoria no mês corrente.
- Exclusão de lançamento.
- Persistência local em SQLite e uso sem internet.

## Requisitos para compilar o APK
- Android Studio recente
- JDK 17
- Android SDK Platform 35
- Conexão com internet na primeira sincronização do Gradle (para baixar o Android Gradle Plugin)

## Compilação
1. Extraia a pasta `MeuFinanceiro`.
2. Abra essa pasta no Android Studio (`File > Open`).
3. Aguarde a sincronização do Gradle e a instalação do SDK Platform 35, se solicitada.
4. Selecione `Build > Build Bundle(s) / APK(s) > Build APK(s)`.
5. O APK de depuração deverá aparecer em `app/build/outputs/apk/debug/app-debug.apk`.

## Estado e limitações
Este é um MVP de lançamentos e resumo mensal. Cartões/faturas/parcelamentos, contas múltiplas, orçamentos, metas, backup/exportação, bloqueio biométrico e Open Finance ainda não foram implementados.

A compilação e os testes em emulador/aparelho ainda precisam ser executados em ambiente com Android SDK e Gradle. Este ambiente de desenvolvimento não possui essas ferramentas; portanto, este ZIP é o projeto-fonte e não um APK validado.

## Gerar APK automaticamente sem instalar Android Studio

O projeto inclui o workflow `.github/workflows/android-apk.yml`. Para usá-lo:
1. Crie uma conta no GitHub (se ainda não tiver) e um repositório novo, por exemplo `meu-financeiro-android`.
2. Envie **todo o conteúdo desta pasta** para a raiz do repositório, mantendo a pasta `.github/workflows`.
3. No GitHub, abra a aba **Actions** e selecione **Build Android APK**.
4. Clique em **Run workflow** (ou aguarde a compilação automática após enviar os arquivos).
5. Quando a execução terminar com sucesso, abra a execução e baixe o artefato `MeuFinanceiro-debug-apk` na seção **Artifacts**.
6. Extraia o ZIP baixado. O arquivo `app-debug.apk` é o instalador para Android.

O workflow usa GitHub Actions com Java 17 e Gradle 8.9. O APK gerado é de depuração, adequado para instalação e testes pessoais; não é uma versão assinada para publicação na Play Store.
