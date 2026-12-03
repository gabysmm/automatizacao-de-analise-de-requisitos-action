# Questionário de avaliação da ferramenta

Instrumento aplicado na avaliação exploratória da ferramenta de análise automatizada de histórias de usuário (HUs), com estudantes de duas turmas do curso de Tecnologia em Análise e Desenvolvimento de Sistemas do IFRN. O questionário foi disponibilizado no Google Formulários, por meio do Google Sala de Aula.

Texto de apresentação exibido aos participantes:

> Este questionário faz parte do TCC sobre análise automatizada de histórias de usuário com LLM e GitHub Actions. Ele leva cerca de 10 minutos. As respostas serão usadas no trabalho sem identificar os participantes.

[Link do questionário](https://docs.google.com/forms/d/111fBR_wTt5hh-8jPkveSJdQE3K4SJ3Jb4_-gFgxBacw/edit)

## Observações sobre a aplicação

- O campo "Nome" era opcional, e nenhum participante o preencheu. Por isso, as respostas são tratadas como anônimas.
- O formulário recebeu 12 respostas. Foram consideradas 11 delas, porque a 12ª foi registrada muito tempo depois da aplicação, quando a análise já estava concluída.
- As questões 12, 13 e 14, que comparavam os modelos, não foram consideradas na análise apresentada no artigo.
- Nas questões 1 e 3, de escala linear, as respostas foram agrupadas em positiva (notas 4 e 5), intermediária (nota 3) e negativa (notas 1 e 2).

## Questões

Todas as questões eram obrigatórias, exceto o campo de nome.

| Nº | Questão | Tipo de resposta | Opções |
| --- | --- | --- | --- |
| – | Nome (opcional) | Resposta curta | – |
| 1 | Qual é a sua familiaridade com escrita de requisitos e histórias de usuário em uma escala linear de 1 a 5? | Escala linear | 1 a 5 (1 = muito difícil; 5 = muito fácil) |
| 2 | Você já tinha utilizado GitHub Actions antes? | Múltipla escolha | Sim; Não |
| 3 | Quão fácil foi configurar a análise (*workflow*, chave, *secret*) em uma escala linear de 1 a 5? | Escala linear | 1 a 5 (1 = muito difícil; 5 = muito fácil) |
| 4 | Em quais etapas você teve dificuldade? | Caixas de seleção | Criar a chave de API na Groq; Criar a *secret* no repositório; Escrever o arquivo *workflow*; Colocar o *workflow* na *main*; Rodar a análise na aba *Actions*; Encontrar os relatórios; Encontrar as *annotations*; Encontrar os *logs*; Trocar o modelo para o Qwen; Nenhuma; Outro |
| 5 | O tutorial apresentado em sala foi suficiente para usar a ferramenta sozinho(a)? | Múltipla escolha | Sim; Não |
| 6 | De forma geral, você considera a ferramenta: | Múltipla escolha | Útil; Não útil; É indiferente |
| 7 | Os problemas apontados eram problemas reais nas suas histórias? | Múltipla escolha | Sim, todos eles; Alguns não; Nenhum era problema real |
| 8 | A ferramenta deixou de apontar algum problema que você percebeu nas histórias? | Múltipla escolha | Sim; Vários; Sim, alguns; Não; Não sei dizer |
| 9 | As sugestões de correção ajudaram a melhorar as histórias? | Múltipla escolha | Um pouco, pode melhorar; Sim, ajudaram muito; Não ajudaram; Outro |
| 10 | As especificações foram claras para quem não é especialista? | Múltipla escolha | Nada claro; Um pouco; Muito claras; Outro |
| 11 | Você usaria a ferramenta em um projeto real? | Múltipla escolha | Sim; Não |
| 12 | Os problemas apontados foram melhores em qual modelo? *(não considerada na análise)* | Múltipla escolha | Qwen; Modelo padrão (gpt-oss-120b) |
| 13 | As sugestões apontadas foram melhores em qual modelo? *(não considerada na análise)* | Múltipla escolha | Qwen; Modelo padrão (gpt-oss-120b) |
| 14 | No geral, qual modelo você preferiu usar? *(não considerada na análise)* | Múltipla escolha | Qwen; Modelo padrão (gpt-oss-120b) |
| 15 | O que você acha que precisa melhorar? | Parágrafo | – |
| 16 | Que outros tipos de problema você gostaria que a ferramenta verificasse? | Parágrafo | – |
| 17 | Conhece alguma ferramenta semelhante? | Parágrafo | – |
