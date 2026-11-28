# GrowingVision: documento de passagem

Projeto de **pesquisa, não comercial**, separado do ActiveLabel em 27/11/2026 por decisão da dona do produto.
O objetivo é ter modelos de visão computacional (classificação, detecção, segmentação) que:
- aprendem objetos **abstratos** (defeitos, texturas, padrões, achados sem nome comum) com **algumas dezenas de
  imagens**;
- generalizam para um conjunto maior;
- **continuam aprendendo** com os dados novos que vão sendo anotados.

Conteúdo gerado com apoio de IA. Os números e as licenças precisam de revisão humana nas fontes originais antes de
qualquer decisão.

## 1. O que há nesta pasta

| Arquivo | O que é |
|---|---|
| `research/00-issue-729.md` | A issue original do ActiveLabel (#729): a pergunta, a primeira pesquisa e o plano dos seniores, exportados com os comentários |
| `research/01-literature-review.md` | Primeira revisão da literatura: modelos, números, licenças, o que é comprovado e o que é hype |
| `research/02-integration-plan.md` | Plano dos seniores (pesquisador de CV, MLOps e UX): correções dos números da revisão 01, candidatos novos, arquitetura, fases com custo, licenças, perguntas abertas e 14 issues propostas |
| `research/discussion/` | Notas de cada especialista (rodada 1) e as críticas cruzadas (rodada 2) |

O plano 02 foi escrito pensando em incluir isso **dentro** do ActiveLabel. Com a separação, use-o como base técnica
(modelos, fases, avaliação e custos) e adapte a parte de "onde fica na tela" para este projeto.

## 2. Conclusões que valem como ponto de partida

- **Não existe um modelo único.** A combinação comprovada tem quatro partes:
  1. embeddings de um modelo de base congelado (DINOv2; SigLIP);
  2. uma cabeça leve ou uma memória de protótipos/k-NN que cresce a cada anotação;
  3. pré-anotação por **exemplos visuais**, não por texto, porque texto falha em conceitos abstratos;
  4. fine-tuning periódico com replay e active learning.
- **Algumas dezenas de imagens servem para pré-anotar, não para o modelo final.** Fora do domínio do COCO, os
  números de few-shot caem muito (veja CD-FSOD e NEU-DET nos docs 01/02). Com fine-tuning leve, o ganho é grande.
- **"Aprendizado contínuo" na prática** é uma memória que cresce mais re-treino com replay. A atualização online
  sem esquecimento ainda é pesquisa. O risco real é regressão, controlada com um conjunto de validação fixo e um
  veredito "Melhor / Sem diferença clara / Pior", sem promoção automática.
- **Defeitos:** a detecção de anomalia, treinada só com imagens normais (PatchCore, AnomalyDINO, via Anomalib), é a
  abordagem mais comprovada. Ela diz "anômalo", não qual defeito.
- **Fases sugeridas no plano 02:**
  1. classificação com DINOv2 e protótipos (M);
  2. conjunto de conferência e active learning;
  3. defeitos (AnomalyDINO);
  4. objetos por exemplo (SAM 2.1 e DINOv2; OWLv2 na CPU);
  5. regiões amorfas;
  6. SAM 3, opcional, só GPU;
  7. sugestão de re-treino;
  8. RF-DETR.

  As fases 1–4 usam só modelos Apache-2.0.

## 3. Decisões da dona do produto

- **Pesquisa e não comercial.** Licenças só de pesquisa (SAM License, DINOv3, pesos CC-BY-NC) são aceitas, mas cada
  uma fica anotada, para o caso de um uso comercial no futuro.
- LLM e VLM ficam fora por enquanto.
- O projeto é separado do ActiveLabel para não aumentar a complexidade nem as responsabilidades dele.

**Perguntas ainda abertas para ela** (detalhes no doc 02, seção 5):
- cache persistente de pesos;
- anotar classes da imagem inteira dentro da ferramenta;
- não usar como exemplo os rótulos aceitos em massa;
- qual tipo de objeto importa mais nos dados dela;
- se há GPU disponível;
- os pesos com acesso controlado (SAM 3, DINOv3) exigem token do Hugging Face e, pelas regras do HBR, aprovação da
  TI e do Comitê de IA.

## 4. Como se conectar ao ActiveLabel (sem depender do código interno dele)

ActiveLabel: repositório `karemdm/activelabel` (público), pasta local `Desktop\activelabel`, versão 0.1.0 publicada.
Ele anota, cura (FiftyOne), divide os dados, treina e pré-anota.

**Formato dos dados no ActiveLabel** (docs/ARCHITECTURE.md seção 2 e docs/DESIGN.md):
- Um workspace em disco, com um projeto por pasta: `images.json`, `annotations.json`, `tasks.json`, `datasets/vN.json`
  (versões imutáveis da divisão train/val/test ou K-fold), `runs/rN`, `models/mN` (`model.json` + pesos) e
  `preannotations.json`.
- O id de uma imagem são os 16 primeiros dígitos hex do SHA-256 do arquivo.
- Um rótulo é `{label, bbox | polygons | keypoints, score?, ...}`, com coordenadas relativas (0 a 1). `score` marca
  uma pré-anotação não revisada.
- Os arquivos levam `format_version`. Não escreva direto nesses arquivos: use a API ou os formatos de
  importação/exportação.

**Pontes recomendadas:**
1. **Entrada para o GrowingVision.**
   - Hoje o caminho é a API REST local do ActiveLabel: `GET /api/projects/{id}/images`, arquivos das imagens,
     rótulos e versões da divisão. Os endpoints estão em docs/DESIGN.md.
   - A exportação de uma versão da divisão em YOLO/COCO ainda é uma issue aberta lá (#234). Quando existir, será a
     ponte mais simples.
2. **Saída para o ActiveLabel**, uma de duas:
   - um modelo que o ActiveLabel usa para pré-anotar. A issue #728 de lá ("enviar um modelo próprio: pesos, ONNX,
     Hugging Face") é exatamente essa ponte;
   - anotações em COCO/YOLO, importadas pelo "Importar anotações", que já tem relatório e revisão antes de
     aplicar.
3. **Active learning.** O ActiveLabel já calcula embeddings, unicidade, quase duplicatas, possíveis erros de rótulo e
   dificuldade (FiftyOne Brain). O GrowingVision pode reaproveitar esses sinais pela API em vez de recalcular.

## 5. Regras de trabalho que vinham do ActiveLabel (recomendado manter)

- **Commits e PRs sem nenhuma atribuição a IA**: sem "Co-Authored-By", sem "Generated with". Regra da dona, em
  todos os projetos.
- PRs pequenos. Merge só com todos os checks do CI verdes. Nunca pular hooks de pre-commit.
- Testes espelham a estrutura de `src/`. Sem funções aninhadas. Imports no topo. Docstrings com Args/Returns.
  Cobertura acima de 80%.
- Textos em pt e en puros, mas os termos técnicos ficam em inglês no pt: frame, grid, batch, epoch, dataset,
  checkpoint, embedding, fine-tuning, few-shot. Task/Job/Fold sem tradução.
- Interface intuitiva, com poucos cliques, usando a largura toda da tela. Testar na interface de verdade, com
  cliques reais, antes de dizer que está pronto.
- Jobs pesados um de cada vez (fila), nunca vários treinos em paralelo na CPU.
- Arquivos temporários fora do Desktop. Remover worktrees e pastas sem uso assim que forem mergeadas.
- **Regras do HBR (organização):**
  - nunca pedir, gerar nem repetir segredos ou tokens (mascarar e orientar a troca);
  - instalar pacotes só com aprovação;
  - confirmar antes de ações externas (publicar, enviar, apagar em sistemas compartilhados);
  - informação de P&D não publicada é confidencial;
  - saída de IA é sugestão sujeita a revisão humana; separar fato de estimativa e citar fontes;
  - incidentes vão para o canal da TI, sem apagar evidências.
- Não mexer no servidor da dona (porta 8090, `~/.activelabel`), no `~/.fiftyone` nem no keyring real ao testar o
  ActiveLabel. Use um servidor isolado.

## 6. Primeiros passos sugeridos

1. Criar o repositório (ou só a estrutura local) com `pyproject.toml`, `src/growingvision/`, `tests/`, CI e
   pre-commit, nos moldes do ActiveLabel.
2. Fazer um benchmark de base em CPU com DINOv2 ViT-S e protótipos/k-NN/logistic regression nos dados da dona (o
   item 13 do plano 02), com um conjunto de validação fixo, para trocar as estimativas de tempo por medidas.
3. Responder com a dona as perguntas da seção 3 antes das fases que dependem delas.
4. Conferir nas tabelas originais as licenças e os números marcados como [Verificar] nos docs 01/02: FSOD-VFM/UPN,
   GF-SAM, MuSc, SAM 3 no transformers fixado, RF-DETR com torch.
