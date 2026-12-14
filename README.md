# Formulário de abastecimento

Exercício em React Native com entrada de quantidade abastecida, distância percorrida e um preço por litro fixo.

## Compatibilidade

**🟡 Depende de cliente compatível.** Expo SDK 49 (`~49.0.15` no manifesto e `49.0.18` no lockfile), React Native `0.72.6`, React `18.2.0`. A CLI vem com o pacote `expo`. O React Native do lockfile declara Node.js `>=16`; esse requisito mínimo não garante compatibilidade com todas as versões posteriores do Node.

A tela inicia um cálculo com `km / (quantidade * 5.52)` e exibe a unidade km/L. Com 100 km e 10 litros, a função devolveu `1.81` em vez de `10.00`; com zero litros, devolveu `Infinity`. Isso é um erro de unidade e validação, independente da versão do Expo.

## Como executar em uma cópia local

```bash
git clone https://github.com/murillobenicio/Expo-Gasolina.git
cd Expo-Gasolina
npm ci --legacy-peer-deps
npx expo install --check
npx expo-doctor@latest
npx expo start --clear
```

Use o Expo Go correspondente ao SDK 49 em um Android físico ou emulador, se o binário estiver disponível. Com o emulador aberto, pressione `a` no terminal. Para iOS, a versão histórica pode ser usada no simulador em macOS. Em iPhone físico, esses SDKs exigem um build próprio compatível ou a atualização do projeto. [Versões do Expo Go](https://expo.dev/go)

Para recuperar a calculadora, explicite a unidade de entrada, calcule `km / litros` quando forem litros e recuse zero antes da divisão.

**Verificação de dezembro de 2026.** A instalação com Node.js 22.22.1 e npm 9.2.0 foi interrompida pela indisponibilidade de DNS para o registro npm no ambiente da auditoria. A inicialização do Metro e a execução em dispositivo permanecem sem confirmação.
