# InsideTheXR

**Jogos de VR (Quest / OpenXR) no seu celular Android — grátis e open-source.**

InsideTheXR é um fork do **[OLFX](https://github.com/samrat1games/OLFX)**, criado por
**Samrat (samrat1games)**, que por sua vez é baseado no **[Monado](https://monado.freedesktop.org/)**,
o runtime OpenXR open-source da Collabora. Quase todo o trabalho é deles: veja os
[Créditos](#créditos).

> 🇺🇸 **English:** InsideTheXR is a free, open-source fork of [OLFX](https://github.com/samrat1games/OLFX)
> by Samrat, built on [Monado](https://monado.freedesktop.org/). It runs Quest/OpenXR games on Android
> phones with camera hand tracking, SBS output and phone/Joy-Con controllers. It does **not** bypass
> store purchase checks. See [NOTICE.md](NOTICE.md) for credits and changes. License: BSL-1.0.

---

## O que ele faz

- **Launcher de VR:** lista seus jogos OpenXR / Quest / Pico instalados, busca, favoritos e importação de APK.
- **Runtime OpenXR embutido (Monado):** o jogo acha o runtime sozinho, sem instalar nada a mais.
- **Runtime por jogo:** Automático, Monado ou OculusXR (quando o aparelho tem o runtime da Meta).
- **Modo de compatibilidade OpenXR** para jogos antigos do Quest (VrApi / OVRPlugin).
- **Hand tracking pela câmera** (Google MediaPipe): suas mãos viram mãos de verdade no jogo, e a pinça vira clique.
- **Controles:** outro celular como controle (pelo Wi-Fi), Joy-Con e gamepad.
- **Tela SBS** (lado a lado) para usar com óculos VR de encaixar o celular.
- **Idiomas:** português (Brasil), inglês e russo.

## ⚠️ Importante: jogos pagos

O InsideTheXR **não contorna a verificação de compra** da loja da Meta. Jogos pagos que pedem
para a Meta confirmar que você é dono **não abrem** no celular, porque o celular não tem os
serviços da Meta.

Funcionam: jogos grátis, demos, jogos do SideQuest sem verificação, jogos OpenXR, projetos
open-source e homebrew.

## Requisitos

- Android **8.0 ou mais novo**, processador **64 bits (arm64)**
- **Giroscópio** e acelerômetro (para virar a cabeça)
- **Câmera** (opcional, para o hand tracking)
- Um óculos VR de celular (tipo Cardboard) para jogar em SBS

## Instalação

1. Baixe o APK mais recente em **[Releases](../../releases)**.
2. **Desinstale o OLFX**, se tiver. Os dois usam o endereço padrão do OpenXR, e o Android não deixa ficarem instalados juntos.
3. Abra o APK e permita "instalar apps desconhecidos" quando o Android pedir.
4. Abra o InsideTheXR, dê permissão de câmera se quiser hand tracking, e escolha um jogo.

## Compilar você mesmo

Precisa de JDK 17 e do Android SDK com NDK `27.0.12077973` e CMake `3.22.1`.

```sh
./gradlew :src:xrt:targets:openxr_android:assembleOutOfProcessDebug
```

O APK sai em `src/xrt/targets/openxr_android/build/outputs/apk/outOfProcess/debug/`.

Detalhes técnicos do launcher e do runtime broker: [OLFX.md](OLFX.md).
Documentação original do Monado: [README-MONADO.md](README-MONADO.md).

## Créditos

- **[OLFX](https://github.com/samrat1games/OLFX)** — **Samrat (samrat1games)**: launcher, runtime broker,
  hand tracking, controles, SBS, patcher de APK e a camada de compatibilidade com o Quest.
- **joaolinz** — sistema dos jogos.
- **[Monado](https://monado.freedesktop.org/)** — **Collabora, Ltd.** e os contribuidores do Monado: o runtime OpenXR.
- **ovrplugin-openxr-shim** — **Daniel Lynch** (MIT).
- **Khronos OpenXR loader** e **Google MediaPipe** (Apache-2.0).

O que o InsideTheXR mudou em relação ao OLFX está em [NOTICE.md](NOTICE.md).

## Licença

[Boost Software License 1.0](LICENSE), a mesma do OLFX e do Monado. Bibliotecas incluídas
mantêm suas próprias licenças (veja `LICENSES/`).
