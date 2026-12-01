# Validação da versão 0.2.1

Este registro distingue verificações de desenvolvimento de validação no equipamento real. As verificações abaixo foram realizadas durante o desenvolvimento em novembro de 2026; o empacotamento para GitHub não altera o código funcional da versão 0.2.1.

## Estado observado

| Área | Evidência e limite |
| --- | --- |
| Identificação da captura | Detectado `USB TV Box`, VID:PID `1F71:3301`, no POCO X7 com Android 16. |
| Acesso USB | Autorização concedida e transferências isócronas iniciadas com 3072 bytes por pacote. |
| Montagem em hardware | Registrado ao menos um quadro RCA completo na versão 0.2. Isso não confirma conteúdo visual, cor ou sincronismo corretos. |
| H.264 de teste | Registrados quadros codificados pelo encoder MediaTek no vídeo de teste. |
| Prévia UTV007 da 0.2 | Bloqueada pelo erro `Keyword 'packed' is reserved` no shader. |
| Shader da 0.2.1 | Corrigido para `uYuyvTexture`; compilação, link e leitura de pixels testados com Mesa EGL/GLES no computador. |
| Imagem no celular com a correção | Validação física pendente. |
| Imagem nos DJI Goggles 2 | Reprodução e atraso ponta a ponta ainda não confirmados/medidos. |

## Verificações de desenvolvimento

- APK 0.2.1, versionCode 3, compilado com Android SDK 35.
- Android Lint sem erros; permanecem avisos de textos fixos e compatibilidade/configuração.
- Dez testes Java aprovados na 0.2, cobrindo AVC, MPEG-TS, distribuição de quadros, HTTP, descrição/controle UPnP e identificação USB. Esse código não foi alterado pela correção do shader.
- Testes nativos PAL/NTSC com conferência de todos os bytes, ordem dos campos, perdas, duplicatas, início de campo ausente e pacotes truncados.
- Vinte mil pacotes aleatórios para cada resolução no teste nativo com AddressSanitizer/UBSan. LeakSanitizer foi desativado por limitação do ambiente de execução; não houve uma verificação automática de vazamentos.
- Verificação MPEG-TS com 60 quadros H.264 reais e comparação de hashes dos quadros decodificados, incluindo entrada no segundo keyframe.
- Binários JNI ARM64 e ARMv7 compilados com NDK r27c e comparados aos arquivos incluídos no APK.
- Assinatura APK v2 e alinhamento ZIP de 16 KB verificados na compilação de desenvolvimento.

### Teste gráfico específico

```bash
python3 verification/check_shader.py
```

O script extrai os shaders de `UtvRenderer.java`, reproduz a falha anterior usando `packed`, compila e vincula a versão corrigida e renderiza uma textura YUYV sintética. Os pixels RGB lidos foram preto `(0,0,0)`, branco `(255,255,255)` e dois vermelhos `(254,0,0)`, dentro da tolerância prevista. Esse teste não foi executado na GPU Mali do celular.

### Teste do montador de quadros

No Linux com GCC:

```bash
gcc -std=c11 -Wall -Wextra -Werror -fsanitize=address,undefined -fno-omit-frame-pointer -g -I app/src/main/cpp verification/test_utv_frame.c app/src/main/cpp/utv_frame.c -o test_utv_frame
ASAN_OPTIONS=detect_leaks=0 ./test_utv_frame
```

### Pendências de hardware

Ainda são necessários testes de imagem, cor/sincronismo, estabilidade prolongada, roteamento Wi-Fi e reprodução nos óculos. O buffer do receptor pode adicionar segundos de atraso. A transmissão DLNA não deve ser usada como imagem principal para pilotar.
