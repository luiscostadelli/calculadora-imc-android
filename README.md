# Calculadora IMC (Android / Java)

Aplicativo Android simples que calcula o Índice de Massa Corporal (IMC) a partir do peso (kg) e da altura (cm).

Feito como primeiro projeto de estudo de desenvolvimento Android, seguindo o curso gratuito **"Início ao Desenvolvimento de Aplicativos Android com Java"** (Udemy, instrutor Gabriel Ferrari).

## Prints

<p align="center">
  <img src="screenshots/app-calculadora-imc.png" alt="Tela do app Calculadora IMC" width="260">
</p>

Trecho do código do botão **Calcular**:

![Código do botão Calcular](screenshots/codigo-calcular-imc.png)

## Funcionalidades

- Campo para digitar o peso em kg
- Barra deslizante (`SeekBar`) para escolher a altura em cm, com o valor atualizado em tempo real
- Botão **Calcular**: mostra o resultado no formato `IMC: 21.85`
- Botão **Limpar**: zera o peso e a altura
- Avisos (`Toast`) para peso ou altura inválidos
- Título com fonte do Google Fonts (Aclonica) e ícone personalizado

## Tecnologias

- Java
- Android Studio
- `ConstraintLayout`, `EditText`, `SeekBar`, `Toast`
- Recursos de string (`strings.xml`), fontes baixáveis e ícone adaptativo

## Como executar

1. Clone este repositório
2. Abra a pasta no Android Studio
3. Aguarde a sincronização do Gradle
4. Execute o app em um emulador ou em um celular (Android 8.0 ou superior, `minSdk 26`)

## Fórmula

```
IMC = peso (kg) / (altura (m) × altura (m))
```

## O que aprendi

- Estrutura básica de um projeto Android
- Criação de telas com XML e `ConstraintLayout`
- Eventos de clique e da `SeekBar` em Java
- Tratamento de erros com `try/catch`
- Uso de recursos (strings, fontes e ícone do app)

## Autor

Luis Gustavo, estudante de Análise e Desenvolvimento de Sistemas.
