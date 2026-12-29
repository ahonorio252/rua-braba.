# Rua Braba — projeto Android

Este projeto empacota o jogo HTML enviado como aplicativo Android usando Capacitor. O jogo original foi mantido em `www/index.html`.

## Requisitos
- Node.js 20 ou superior
- Android Studio (com Android SDK)
- Java 17
- Internet para baixar dependências e para o multiplayer online

## Gerar o projeto Android
Abra um terminal nesta pasta e execute:

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

No Android Studio, aguarde a sincronização do Gradle e use **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

O APK de depuração normalmente ficará em:
`android/app/build/outputs/apk/debug/app-debug.apk`

## Multiplayer online
O jogo original usa PeerJS e cria conexões P2P. O Android precisa de internet e o serviço de sinalização PeerJS precisa estar acessível. A conexão P2P também pode falhar em redes restritivas/NAT; para maior confiabilidade em produção, configure um PeerServer próprio com TLS e servidores TURN.

## Observações
- O código Three.js e PeerJS é carregado de CDNs, portanto a primeira abertura e o multiplayer exigem internet.
- Este pacote é o projeto-fonte preparado, não um APK compilado. A compilação final precisa do Android SDK/Android Studio.
- Identificador Android: `com.ruabraba.game`.
