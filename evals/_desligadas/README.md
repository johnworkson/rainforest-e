# Evals desligadas

Estes casos dependem de skills com `disable-model-invocation: true` (design `atrito-poda`, D3; decisão Q88 de 2026-12-11). Com a marca, o modelo não consegue chamar essas skills, então os casos não podem passar.

`scripts/eval-gatilho.sh` lê só `evals/*/case.yaml`, por isso não varre esta pasta.

Para voltar um caso: tire a marca `disable-model-invocation: true` da skill correspondente e mova a pasta de volta para `evals/`.
