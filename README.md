# PSIKOPAPA Android — APK de teste

APK pública de teste da app **PSIKOPAPA (Clube Musical)** para telemóveis
Android ARM64. Este repositório existe apenas para distribuir a APK de teste:
qualquer pessoa pode descarregar sem ter acesso ao repositório de
desenvolvimento (privado).

## Download

Descarrega a APK mais recente na página de [Releases](../../releases):

- **`PSIKOPAPA-Android-ARM64-2026-12-17-v65.apk`** — v65, 2026-12-17.

## Requisitos

- Android 10 (API 29) ou posterior.
- Arquitetura `arm64-v8a` (telemóveis normais; não serve para a maioria dos
  emuladores x86).
- Conta Apple (Sign in with Apple) e **subscrição Apple Music ativa** para
  ouvir música; sem subscrição podes navegar, mas não reproduzir.

## Instalação

1. Abre o ficheiro `.apk` descarregado no telemóvel.
2. Se pedida, autoriza "instalar aplicações desconhecidas" para o teu
   browser/gestor de ficheiros.
3. Abre a **PSIKOPAPA**, entra com a conta Apple e liga o Apple Music quando
   a app pedir.

## Regras do teste

- **Só a app PSIKOPAPA é necessária.** Nunca instales nem abras a app
  Apple Music externa (`com.apple.android.music`).
- A verificação de subscrição corre no browser dentro da própria PSIKOPAPA;
- Nunca é pedida password, 2FA nem códigos da app.

## O que testar

1. Entra e sai da app; mantém a sessão após fechar e reabrir.
2. Música → Playlists → PSIKOPAPA → **Tocar** (deve arrancar sozinho ~7s
   após o primeiro toque; nos toques seguintes é imediato).
3. Durante reprodução: play/pause, seguinte/anterior, repetição, volume
   (a fila e o play não devem piscar).
4. Estatísticas: deve mostrar faixas e artistas ouvidos após escutas
   qualificadas (≥30s).

## Integridade

`SHA-256` da APK v65 (2026-12-17):

```
b0ef165e8bcf91ffc98b04a83530f12adc826f8d5a1eeb1885a10094a95187a1
```

Compara com `sha256sum` / `certutil -hashfile ... SHA256` antes de instalar.

A APK é assinada com a chave Android Debug (teste). O pacote é
`club.com.psikopapa` (versionCode 65, minSdk 29, targetSdk 34).
