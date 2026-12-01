# Jaidis OTG DLNA

Aplicativo Android experimental para receber vídeo de uma placa de captura USB pelo cabo OTG, mostrar uma prévia no celular e disponibilizar a imagem para um receptor DLNA na rede Wi-Fi local. O receptor de referência do projeto é o **DJI Goggles 2**.

**Versão do código: 0.2.1 · Java + C/JNI · Android 8.0 ou superior · ARM64/ARMv7**

> Projeto em desenvolvimento. A recepção de um quadro USB foi observada em teste com uma captura UTV007, mas a imagem corrigida e a reprodução nos Goggles 2 ainda precisam de validação no equipamento real. A transmissão DLNA pode acumular segundos de atraso: use para assistir, não como imagem principal para pilotar.

## Recursos

- Captura **UVC** por meio da biblioteca UVCAndroid.
- Driver nativo próprio para **UTV007/USBTV007**, incluindo o identificador `1F71:3301` encontrado em dispositivos chamados USB TV Box.
- Seleção de **NTSC, PAL e PAL-M** para a entrada RCA da captura UTV007.
- Prévia local e conversão YUYV na GPU para o driver UTV007.
- Codificação H.264 e transmissão contínua MPEG-TS por HTTP local.
- Busca de receptores DLNA por SSDP e controle UPnP AVTransport.
- Vídeo de teste com barras de cor, movimento e relógio para comparar o atraso entre celular e receptor.
- Qualidade de envio de 1, 2 ou 4 Mb/s e modo alternativo de compatibilidade.
- Diagnóstico com identificação USB e mensagens de abertura, recepção e codificação.

A versão atual transmite **somente vídeo, sem áudio**. Mantenha o app aberto: a transmissão é encerrada ao sair dele ou bloquear a tela. Não é necessário root. O aplicativo não exige conta e não usa um serviço de nuvem para transmitir o vídeo.

## Compatibilidade e requisitos

| Item | Requisito ou situação |
| --- | --- |
| Sistema | Android 8.0 / API 26 ou superior. |
| Processador | ARM64 ou ARMv7; o pacote não inclui bibliotecas x86. |
| Conexão USB | Celular com USB Host/OTG, adaptador adequado e autorização USB concedida ao app. |
| Captura UVC | Deve anunciar uma interface USB Video Class; a compatibilidade de cada modelo precisa de teste. |
| Captura UTV007 | IDs reconhecidos: `1F71:3301`, `1F71:3306` e `1B71:3002`. |
| Entrada UTV007 | Vídeo composto pelo RCA amarelo. O driver não controla o sintonizador de TV do aparelho. |
| Codificação | Codificador H.264 disponibilizado pelo Android. |
| Rede | Celular e receptor na mesma rede Wi-Fi/LAN, com comunicação entre os dispositivos. |
| Receptor | DLNA com serviço AVTransport e reprodução do fluxo enviado. O modelo de referência é o DJI Goggles 2. |

**RCA é um conector, não um protocolo USB.** Placas visualmente parecidas podem usar chips diferentes. STK1160 e outras famílias que não sejam UVC ou os UTV007 identificados acima ainda não são suportadas.

O aparelho usado nos testes parciais foi um **POCO X7 com Android 16**, com uma captura **USB TV Box `1F71:3301`**. Consulte [VERIFICACAO.md](VERIFICACAO.md) para distinguir o que já foi observado do que continua pendente.

## Como usar

### 1. Preparar a rede e testar os óculos

1. Conecte o celular e os Goggles 2 à mesma rede Wi-Fi.
2. Nos óculos, abra **Mais → Transmissão sem fio** e mantenha a função ativa.
3. No aplicativo, toque em **Vídeo de teste**.
4. Toque em **Buscar óculos**, selecione o receptor encontrado e toque em **Transmitir**.
5. Confira se a imagem e o relógio aparecem no receptor. Um comando Play aceito ou uma conexão HTTP aberta não comprovam, sozinhos, que o vídeo está visível.

A rede local não precisa de acesso à internet para a transmissão. O roteador Wi-Fi do próprio celular também pode ser testado, conectando os óculos a ele; a descoberta depende do comportamento de rede do celular e do firmware. Se houver dificuldade, tente um roteador comum com os dois dispositivos na mesma rede.

### 2. Abrir a captura RCA

1. Toque em **Parar tudo** caso o vídeo de teste esteja ativo.
2. Conecte a fonte de vídeo ao RCA amarelo da captura e a captura ao cabo OTG do celular.
3. Para UTV007, selecione o padrão da fonte: **NTSC**, **PAL** ou **PAL-M**. Se não souber, comece em NTSC.
4. Toque em **Conectar captura**, selecione a placa e autorize o acesso USB. Conceda também a permissão de câmera quando solicitada.
5. Confira a prévia no celular e, depois, selecione o receptor e toque em **Transmitir**.

Se a imagem estiver sem cor ou sem sincronismo, toque em **Parar tudo**, troque o padrão e conecte a captura novamente. Comece com a qualidade de envio **Padrão — 2 Mb/s**, escolhida antes de abrir a fonte. Aumentar o bitrate não elimina o buffer do receptor.

O relógio do vídeo de teste e o relógio local usam a mesma origem de tempo. Compará-los simultaneamente oferece uma estimativa do atraso naquele momento; a atualização dos visores e a leitura manual limitam essa comparação.

## Compilar o APK

### Ferramentas e versões

| Componente | Versão utilizada/configurada |
| --- | --- |
| JDK | 17 ou 21. |
| Android SDK | Plataforma 35. |
| Gradle Wrapper | 8.11.1, incluído no projeto. |
| Android Gradle Plugin | 8.9.3. |
| UVCAndroid | 1.0.13. |
| Android NDK | r27c para reconstruir o driver nativo; dispensável no build habitual com os binários incluídos. |

Abra no Android Studio a pasta que contém `settings.gradle` e aguarde a sincronização das dependências. O primeiro build requer internet para baixar o Gradle, as ferramentas necessárias e as bibliotecas, se ainda não estiverem no cache. Configure o Android SDK na sua máquina; `local.properties` é um arquivo local e não acompanha o projeto.

No **Windows**, pelo terminal na raiz do projeto:

```bat
gradlew.bat :app:assembleDebug
```

No **Linux/macOS**:

```bash
chmod +x gradlew
./gradlew :app:assembleDebug
```

O APK será gerado em `app/build/outputs/apk/debug/app-debug.apk`. Esse comando gera uma compilação de teste com assinatura de desenvolvimento, não uma versão de produção para a Play Store.

Para atualizar uma instalação preservando a mesma assinatura de teste, use a chave original separadamente do repositório:

```bash
./gradlew -PjaidisDebugStore=/caminho/para/Jaidis_OTG_DLNA_debug.keystore :app:assembleDebug
```

Sem essa propriedade, o Gradle usa a chave de desenvolvimento local da máquina. Uma chave diferente impede atualizar diretamente uma instalação assinada com a anterior. Não publique chaves privadas de assinatura no repositório.

### Reconstruir o driver UTV007

Os binários nativos em `app/src/main/jniLibs/` permitem compilar o app sem reconstruir o driver. Se alterar o código C, instale Python 3 e Android NDK r27c e execute:

```bash
python3 verification/build_native.py /caminho/para/android-ndk-r27c
```

Depois, execute novamente o build Gradle. Todos os fontes JNI e do montador de quadros estão em `app/src/main/cpp/`.

## Estrutura do código

| Caminho | Conteúdo |
| --- | --- |
| `app/src/main/java/br/com/jaidis/otgdlna/` | Interface, captura, renderização, codificação e escolha da rede local. |
| `app/src/main/java/br/com/jaidis/otgdlna/core/` | AVC, multiplexador MPEG-TS, distribuição de quadros, servidor HTTP e cliente DLNA/UPnP. |
| `app/src/main/cpp/` | Transporte USBTV007 por JNI, registros e montagem dos quadros YUYV. |
| `app/src/main/jniLibs/` | Bibliotecas UTV007 pré-compiladas para ARM64 e ARMv7. |
| `app/src/test/` | Testes Java do transporte, metadados, controle DLNA e identificação USB. |
| `verification/` | Scripts de compilação nativa e verificações adicionais de vídeo, shader e quadros. |
| `third_party/` | Fontes de referência e avisos dos componentes de terceiros. |
| `gradle/wrapper/` | Gradle Wrapper para reproduzir o build. |

## Testes e diagnóstico

Testes Java e análise Android, a partir da raiz do projeto:

```bash
./gradlew :app:testDebugUnitTest :app:lintDebug
```

No Windows, substitua `./gradlew` por `gradlew.bat`.

| Verificação adicional | Comando e requisitos |
| --- | --- |
| Shader YUYV | `python3 verification/check_shader.py` — Linux com Mesa EGL/GLES. Reproduz o erro antigo de palavra reservada e testa compilação, link e pixels renderizados. |
| MPEG-TS | `python3 verification/check_mux.py` — Python 3, JDK, FFmpeg e ffprobe no PATH. Compara os quadros antes/depois da multiplexação e testa entrada no segundo keyframe. |
| Quadros UTV007 | Fontes e comando de teste com GCC/AddressSanitizer em [VERIFICACAO.md](VERIFICACAO.md). |

Essas verificações não substituem testes com o celular, a captura, a fonte RCA e o receptor reais.

### Problemas comuns

| Sintoma | O que conferir |
| --- | --- |
| Nenhum dispositivo USB | Conexão, cabo/adaptador OTG e alimentação da captura. |
| Identificado como outro driver | Copie o VID:PID; o chip pode não pertencer às famílias suportadas. |
| UTV007 abre, mas não recebe quadros | Sinal RCA, padrão selecionado e diagnóstico completo. |
| Erro SUBMITURB/REAPURB | Copie a mensagem com o errno; o acesso isócrono depende do kernel/firmware Android. |
| Imagem sem cor ou sincronismo | Pare a fonte, troque NTSC/PAL/PAL-M e conecte novamente. |
| Imagem preta/azul apesar de receber quadros | Verifique a fonte RCA: uma captura pode gerar quadros mesmo sem sinal analógico válido. |
| Óculos não encontrados | Mesmo Wi-Fi, transmissão sem fio ativa e ausência de isolamento entre clientes na rede. |
| Play aceito, mas sem imagem | Teste o vídeo de teste e a opção de compatibilidade alternativa. |
| Transmissão para ao sair do app | Comportamento da versão atual; mantenha o app aberto. |

Use **Copiar diagnóstico** para relatar uma falha. Informe versão do app, celular/Android, identificação USB e o ponto em que a operação parou. O campo **Adicionar por endereço** aceita a URL HTTP completa da descrição UPnP do receptor; somente o IP não informa o caminho e a porta do serviço.

## Versões

- **0.2.1:** corrige o uso da palavra reservada `packed` no sampler GLSL ES 1.00, substituindo-a por `uYuyvTexture`; inclui verificação gráfica específica.
- **0.2.0:** adiciona o driver UTV007/USBTV007, seleção NTSC/PAL/PAL-M e mensagens de diagnóstico da recepção.
- **0.1.0:** implementação inicial com captura UVC, vídeo de teste e transporte DLNA.

## Publicar este código no GitHub

1. Descompacte o pacote e abra a pasta `jaidis-otg-dlna`.
2. Crie um repositório no GitHub ou abra um repositório destinado a este projeto.
3. Use **Add file → Upload files** e envie o **conteúdo dessa pasta**, preservando suas subpastas. O `README.md`, `settings.gradle`, `build.gradle`, `app/` e `gradle/` devem ficar na raiz do repositório.
4. Confira se os arquivos de ponto, como `.gitignore` e `.gitattributes`, também foram incluídos e confirme o envio.

O ZIP é uma embalagem para download: descompacte-o antes de enviar o código ao repositório. Se também distribuir um APK, você pode anexá-lo a uma release, preservando a versão e os avisos de licença correspondentes.

[Instruções oficiais de upload de arquivos do GitHub](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository).

## Licença e referências

O código original do aplicativo está sob a [licença MIT](LICENSE). Dependências e trechos de referência mantêm suas próprias licenças; consulte [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) e `third_party/`. Preserve esses arquivos ao redistribuir o projeto.

- [UVCAndroid](https://github.com/shiyinghan/UVCAndroid).
- [Driver usbtv do Linux v6.12](https://github.com/torvalds/linux/tree/v6.12/drivers/media/usb/usbtv).
- [Android USB Host](https://developer.android.com/develop/connectivity/usb/host).
- [Android MediaCodec](https://developer.android.com/reference/android/media/MediaCodec).
- [Suporte oficial DJI Goggles 2](https://www.dji.com/support/product/goggles-2).

Este é um projeto independente, sem afiliação com DJI ou Xiaomi.
