# Tech Challenge 3 - Fine-Tuning em Foundation Model

Neste tech challenge, o objetivo foi utilizar um Foundation Model de nossa escolha para absorver o conteúdo do `trn.json` (disponibilizado em aula) para servir como um agente de perguntas e respostas sobre os dados contidos no JSON.

## Foundation Model Escolhido:

Com o objetivo de fazer a análise no Google Colab, utilizei o `google/gemma-2b-it`, disponível em https://huggingface.co/google/gemma-2b-it

### Como utilizar o Foundation Model:

Para utilizar o Foundation Model Open Source escolhido, foi necessário criar uma conta no Hugging Face, aceitar os termos de serviço do modelo e gerar um token com permissão "Write" (escrever) para que o modelo seja baixado e autenticado no código.

### Dificuldades encontradas:

É necessária uma ótima GPU para fazer treinos de IA localmente. Não é incomum encontrar Foundation Models que recomendem 15 GB+ de VRAM, além de fazerem uso de tecnologias encontradas apenas em GPUs mais recentes.
<br>Para contornar esse problema, utilizei o Google Colab, porém, algumas vezes, tive o infortúnio de o tempo máximo da VM acabar sem completar o treinamento, fazendo com que todo o progresso fosse perdido.
<br>Para fazer funcionar no Google Colab, tive que buscar por modelos leves e reduzir o tamanho da amostra, pois o JSON, já filtrado, ainda tinha cerca de 1 GB e continha algo em torno de 1.400.000 produtos.
<br>Após vários ajustes finos nos dados e no modelo, consegui rodar um Fine-Tuning no Google Colab gratuito. Não continha todos os produtos e descrições, mas o resultado foi excelente.


#### Aluno: Lucas Silveira Campos
#### RM: rm364591

### Link do Colab:  https://colab.research.google.com/drive/1b8L6198zOsqsh29BAIebJXdwPGZRevFV?usp=sharing


OBS: Devido ao tamanho dos `trn.json` não consegui fazer upload no github. Apenas do código que filtra (na subpasta /data) e o main
