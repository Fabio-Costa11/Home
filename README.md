# Home

Protótipo de aplicação Android de casa inteligente. Projeto escolar desenvolvido em 2018.

## O que faz

- Cria, altera e remove divisões da casa.
- Em cada divisão, regista e lista dispositivos: iluminação, portas, estores, ar condicionado, alarmes, áudio e TV.
- Envia e lê os dados de um serviço web (PHP) através de pedidos HTTP.

## Tecnologias

- Java e Android SDK (compileSdk 27, minSdk 19)
- Volley para os pedidos HTTP (GET e POST)
- Processing for Android e Ketai (`app/libs`) num ecrã experimental (`Sketch.java`)

## Estrutura

```
app/src/main/java/com/example/asus/home/
├── Adicionar*.java   # formulários para adicionar dispositivos
├── Listar*.java      # listas de dispositivos por tipo
└── Divisao*.java     # gestão das divisões
```

## Limitações

- O serviço web usado no projeto estava alojado num serviço gratuito que pode já não estar disponível. Sem ele, a app abre mas não carrega nem grava dados.
- Os endereços do serviço estão escritos diretamente no código e usam HTTP sem encriptação.
- Projeto de 2018: usa as bibliotecas antigas `com.android.support` e uma versão antiga do Gradle. Para compilar no Android Studio atual é preciso migrar para AndroidX e atualizar o Gradle.
- Não controla dispositivos reais. Simula o registo de equipamentos num servidor.
