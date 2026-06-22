# Residência em Visão Computacional — Nexvisual

Projetos desenvolvidos no curso da Residência em Visão Computacional Nexvisual.

## Desafios

| Pasta | Tema | Notebook |
|-------|------|----------|
| `Desafio 1` | Borrar fundo / detecção de faces (Haar Cascade) | `VC_Desafio_1.ipynb` |
| `Desafio 2` | Reconhecimento facial (OpenFace + SVM) | `VC_Desafio_2.ipynb` |
| `Desafio 3` | Rastreamento de objetos (YOLO) | `VC_Desafio_3.ipynb` |
| `Desafio 4` | Reconhecimento de poses (YOLO Pose) | `VC_Desafio_4.ipynb` |

## Como executar

1. Abra o notebook e execute a célula de instalação (`pip3 install ...`).

3. Execute as células na ordem.

## Arquivos não incluídos (baixados automaticamente)

Modelos grandes não estão no repositório para manter o tamanho leve:

- **Desafio 2:** `openface_nn4.small2.v1.t7` e `res10_300x300_ssd_iter_140000.caffemodel`
- **Desafio 3:** `yolo11n.pt` (Ultralytics)
- **Desafio 4:** `yolo11n-pose.pt` (Ultralytics)
- **Desafio Final:** dataset em `Desafio Final/aircraft_defect_v2/`

Para rodar localmente, deixe o download automático ocorrer ou baixe os pesos/datasets e coloque-os nas pastas indicadas pelos notebooks.
