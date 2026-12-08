# RG-Turbo Cleaner

Aplicativo Android nativo em Kotlin + Jetpack Compose, com interface premium escura.

## Projeto
O código-fonte Android está dentro de `RG-Turbo_Cleaner_Projeto.zip`, na pasta `AndroidTurboCleaner/`.

## Recursos da versão inicial
- Monitor de RAM, armazenamento, bateria e temperatura da bateria (quando fornecida pelo fabricante).
- Gráficos de histórico atualizados durante a execução.
- Indicador de CPU baseado em `/proc/stat` quando o fabricante permite a leitura.
- Atalhos para as configurações oficiais de armazenamento, aplicativos e bateria.
- Sem exclusão automática de arquivos nem encerramento forçado de processos de terceiros.

## Gerar o APK pelo GitHub
1. Abra a aba **Actions** deste repositório.
2. Selecione **Build Android APK**.
3. Clique em **Run workflow**.
4. Quando terminar, abra a execução e baixe o artefato **RG-Turbo-Cleaner-debug-apk**.

Também há execução automática quando o ZIP do projeto ou o workflow é alterado.

## Limitações importantes do Android
Aplicativos comuns não podem encerrar livremente processos de outros aplicativos nem limpar seus dados privados. O RG-Turbo Cleaner encaminha o usuário às telas oficiais do Android para que ele decida quais ações realizar. A disponibilidade de métricas varia conforme a versão do Android e o fabricante.

## Requisitos locais
- Android Studio recente
- JDK 17
- Android SDK 35
- Gradle 8.9
