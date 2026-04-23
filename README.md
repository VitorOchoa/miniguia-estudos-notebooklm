# miniguia-estudos-notebooklm

O tema escolhido foi Modelos de Large Language Models (LLM) e Vision Language Models, (VLM).

Os objetivos principais deste material são:

* Entender os fundamentos teóricos e práticos de LLMs e VLMs.
* Explorar aplicações em diferentes áreas (educação, saúde e entretenimento).
* Documentar o processo de engenharia de prompts e as dificuldades enfrentadas.
* Produzir um miniguia de estudo com resumos, glossário e prompts reutilizáveis.

## Prompt
**"De forma resumida, o que é LLM"**

### Retorno
"Os Large Language Models (LLMs), ou Grandes Modelos de Linguagem, são modelos de deep learning treinados em volumes massivos de dados para entender, gerar e raciocinar em linguagem natural
. Eles são fundamentados na arquitetura de transformador, que permite capturar padrões complexos em sequências de texto e lidar com a linguagem humana não estruturada em escala
.
Esses modelos operam essencialmente como "máquinas de previsão estatística", calculando a probabilidade da próxima palavra em uma sequência com base em padrões aprendidos durante o treinamento
. O funcionamento envolve a tokenização do texto e o uso de mecanismos de autoatenção, que ajudam o modelo a compreender o contexto e as relações entre palavras, mesmo que estejam distantes entre si no texto
.
Atualmente, os LLMs evoluíram de simples módulos de geração de texto para agentes autônomos capazes de realizar planejamento, tomar decisões e interagir com ferramentas externas em diversas aplicações do mundo real"

## Prompt
**"DE forma resumida, o que é VLM"**

#### Retorno
"De forma resumida, um Vision-Language Model (VLM) é uma arquitetura de inteligência artificial multimodal projetada para processar, compreender e gerar conteúdo que integra simultaneamente informações visuais e textuais
. Enquanto os LLMs tradicionais são limitados ao texto, os VLMs funcionam como uma ponte entre o domínio visual (imagens e vídeos) e o linguístico, permitindo que a máquina "enxergue" e raciocine sobre o que vê
.
Os principais pontos que definem um VLM são:
Arquitetura Integrada: Utiliza um codificador de visão (para converter imagens em vetores numéricos), um codificador de linguagem (para processar texto) e um mecanismo de fusão ou projetor que alinha ambas as modalidades em um espaço semântico compartilhado
.
Tokenização Multimodal: O modelo converte dados visuais em tokens de imagem, permitindo que a arquitetura do Transformer processe informações visuais de forma nativa, da mesma maneira que processa palavras
.
Capacidades Fundamentais: As tarefas mais comuns incluem VQA (responder perguntas sobre uma imagem), legendagem automática (gerar descrições para fotos), busca multimodal (encontrar imagens via texto e vice-versa) e a geração de imagens a partir de instruções
.
Aplicações Reais: São fundamentais em áreas como acessibilidade (descrever o mundo para deficientes visuais), saúde (análise de exames médicos com laudos), robótica (seguir comandos verbais em ambientes físicos) e educação
.
Em essência, um VLM permite que os modelos de IA não apenas leiam documentos, mas também interpretem gráficos, fotos e contextos visuais complexos de maneira similar à cognição humana"

## Prompt
**"Qual a diferemca entre LVM e VLM"**

#### Retorno
"A principal diferença entre LLMs (Large Language Models) e VLMs (Vision-Language Models) reside na multimodalidade: enquanto os LLMs são limitados ao processamento de texto, os VLMs conseguem "enxergar" e interpretar informações visuais integradas à linguagem
.
Abaixo, detalho as distinções técnicas e funcionais com base nas fontes:
1. Entradas e Modalidades
LLM (Puro): Foca exclusivamente em processamento de texto
. Ele recebe documentos (como PDFs ou sites) e prompts textuais, processando-os como sequências de palavras ou subpalavras (tokens)
.
VLM: É um modelo multimodal, o que significa que pode aceitar simultaneamente texto e arquivos de imagem (ou vídeos) como entrada
. Ele preenche a lacuna que impede os LLMs tradicionais de lerem fotos, gráficos ou notas manuscritas
.
2. Arquitetura Técnica
LLM: Utiliza a arquitetura de transformador otimizada para modelar dependências sequenciais em dados linguísticos
. Ele funciona prevendo estatisticamente a próxima palavra em uma sequência
.
VLM: Incorpora componentes adicionais para lidar com a visão. Sua estrutura básica geralmente inclui:
Codificador de Visão (Vision Encoder): Transforma imagens em dados numéricos de alta dimensão (vetores de características)
.
Projetor: Mapeia esses vetores de imagem para um formato de tokens de imagem, alinhando-os com o espaço de representação de texto usado pelo LLM
.
Mecanismo de Fusão: Permite que o modelo analise como os tokens de imagem e de texto se relacionam entre si
.
3. Capacidades e Tarefas
LLM: Excelente em tarefas puramente linguísticas, como resumo de textos, tradução, geração de código e raciocínio lógico baseado em palavras
.
VLM: Permite operações que cruzam as fronteiras entre modalidades
. Algumas tarefas exclusivas incluem:
VQA (Visual Question Answering): Responder perguntas sobre o conteúdo de uma imagem (ex: "o que está acontecendo nesta rua?")
.
Legendagem (Captioning): Gerar descrições em linguagem natural para uma imagem
.
Análise de Gráficos: Interpretar tendências em relatórios de vendas ou gráficos complexos dentro de PDFs
.
4. Requisitos Computacionais
Os VLMs geralmente exigem mais recursos computacionais do que os LLMs de escala comparável
. Isso ocorre porque o processamento de imagens não tem uma estrutura de token natural como o texto, exigindo codificadores pesados e gerando um grande volume de tokens, o que pode aumentar o uso de memória e tornar a inferência mais lenta"

## Prompt
**Qual o uso de vlm e llm no mercado atual, e onde se destaca seu uso**

### Retorno
"No mercado atual, o uso de LLMs (Large Language Models) e VLMs (Vision-Language Models) está transformando a forma como empresas processam informações e automatizam tarefas complexas, integrando-se em diversos setores industriais e de serviços.
1. Uso dos LLMs no Mercado
Os LLMs são amplamente utilizados para tarefas que envolvem linguagem natural não estruturada em escala
. Seus usos principais incluem:
Desenvolvimento de Software: Automação de testes, geração de código e diagnóstico de falhas em sistemas de nuvem
.
Saúde e Pesquisa Científica: Suporte a decisões clínicas, processamento de prontuários eletrônicos (EHR), descoberta de novos medicamentos e experimentos autônomos em química
.
Atendimento e Operações de Negócios: Criação de assistentes de IA para suporte ao cliente, sumarização de relatórios extensos, redação de memorandos jurídicos e análise de sentimento de consumidores
.
Sistemas de Recomendação: Simulação de comportamento de usuários para testes e diálogos interativos de recomendação
.
2. Uso dos VLMs no Mercado
Os VLMs destacam-se por sua capacidade multimodal, permitindo que as máquinas "enxerguem" e interpretem o mundo visual
. Suas aplicações práticas abrangem:
Acessibilidade: Aplicações que descrevem ambientes urbanos em tempo real para deficientes visuais e respondem a perguntas específicas sobre o entorno ("qual o número deste ônibus?")
.
Análise de Documentos Complexos: Interpretação de gráficos e tabelas em relatórios de vendas ou extração de dados de recibos digitalizados
.
Saúde: Diagnóstico assistido pela análise integrada de imagens médicas (raios-X, tomografias) e laudos textuais
.
Automação Editorial: Curadoria automática de fotos para jornalismo e geração de legendas para bancos de imagens
.
Condução Autônoma e Robótica: Uso de Vision Language Planning (VLP) para que carros autônomos tomem decisões baseadas no que veem à frente e robôs sigam comandos verbais relacionados ao ambiente físico
.
3. Onde o uso se destaca
LLMs se destacam em Agentes Autônomos: Eles não funcionam mais apenas como geradores de texto, mas como agentes capazes de planejar, raciocinar e interagir com ferramentas externas para resolver problemas complexos em fluxos de trabalho de pesquisa e engenharia
.
VLMs se destacam na Ponte Multimodal: Sua grande vantagem é a capacidade de fundir informações visuais e textuais em um espaço semântico compartilhado, permitindo que sistemas de IA realizem raciocínios que exigem a integração de ambas as fontes, como o Visual Question Answering (VQA)
.
Contexto Brasileiro: No mercado nacional, destaca-se o esforço para adaptar esses modelos ao português brasileiro, com projetos como o BR-ImageText e o PT-VLM, que visam reduzir a dependência de modelos treinados apenas em inglês e capturar nuances culturais locais"

## Prompts Reutilizáveis

- "Explique [conceito] em linguagem acessível para iniciantes."  
- "Compare LLM e VLM destacando vantagens, limitações e aplicações práticas."  
- "Crie um resumo esquemático de [tema ou artigo] em até 5 pontos."  
- "Liste aplicações de VLM em [área específica, ex.: saúde ou educação]."  
- "Forneça exemplos de uso de LLM em [contexto profissional]."  
- "Explique como os Transformers possibilitaram avanços em LLM e VLM."  
- "Cite desafios éticos e técnicos relacionados ao uso de LLM e VLM."

## Glossário

- **Token:** Unidade mínima de entrada em um modelo de linguagem.  
- **Embedding:** Representação vetorial de palavras ou imagens.  
- **Transformer:** Arquitetura baseada em atenção que revolucionou NLP e multimodalidade.  
- **Autoatenção:** Mecanismo que permite ao modelo relacionar palavras distantes em um texto.  
- **Multimodalidade:** Capacidade de processar diferentes tipos de dados (texto, imagem, áudio).  
- **VQA (Visual Question Answering):** Responder perguntas sobre o conteúdo de uma imagem.  
- **Captioning:** Geração de descrições automáticas para imagens.  
- **Fine-tuning:** Ajuste de um modelo pré-treinado para uma aplicação específica.  

## Fontes:

> Texto
* https://link.springer.com/article/10.1007/s10462-025-11471-9
* https://ia-labs.com.br/wp-content/uploads/2025/07/Vision-Language-Models-VLMs.pdf
* https://www.ibm.com/br-pt/think/topics/large-language-models

> Video
* https://www.youtube.com/watch?v=2JairFgKPb4
* https://www.youtube.com/watch?v=lOD_EE96jhM
