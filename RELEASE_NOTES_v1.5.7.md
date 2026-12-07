# GDVCam16 1.5.7 (22)

Corrige o encerramento do `cameraserver` no Redmi Note 14 Pro / malachite com
HyperOS `OS3.0.306.0.WOOMIXM`. O arquivo `hook.off` persistia após a atualização
do sistema e continuava usando os offsets da versão 3.0.304. O app agora resolve
os offsets usando o hash do binário atual a cada ativação.

- Perfil verificado: SHA-256 `1f30248e007d4bf34f86858e27eba0604fdee0b02e4f953e4e7537b91d2e1013`.
- `processCaptureResult`: `2547e0`; `Camera3Stream::setUsage`: `22fda0`.
- Preserva o wrapper nativo e a biblioteca base usados no APK 1.5.6-exp do aparelho.
- Mantém os recursos visuais da versão instalada.

Validação em 7 de dezembro de 2026: build com apktool 2.11.1 concluído, motor
ativo, câmera recebendo quadros sem novos crashes durante o teste e substituição
visual confirmada pelo proprietário. O perfil correspondente foi publicado no
servidor como `functional`, mantendo o modo de recuperação `standard`.

## Build

A fonte desta versão é `decompiled/apliqxcam-working`, não o projeto original
`decompiled/apktool-readable` mencionado no README histórico.

```sh
java -jar tools/apktool.jar b --use-aapt2 decompiled/apliqxcam-working -o dist/GDVCam16-1.5.7-unsigned.apk
```

Alinhe e assine o resultado com a chave original antes de distribuí-lo como
atualização. O certificado SHA-256 do APK 1.5.6-exp instalado é
`8787d9f6f6190d8129909adc2fdab2489f0424733af1576451a340884ce192f4`.
A chave privada não faz parte deste repositório.
