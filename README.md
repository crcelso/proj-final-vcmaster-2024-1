# Projeto de Video Analytics para Identificação de Veículos Procurados

Alunos:

**Celso Rocha de Cunto - Matrícula: 232100493**

**Bernardo Rodrigues Borges Loureiro - Matrícula: 241100443**

Orientador:

**Prof. Vitor Bento de Souza**

---

Trabalho apresentado ao curso [VC MASTER](https://ica.ele.puc-rio.br/cursos/computer-vision-master/) como pré-requisito
para conclusão de curso e
obtenção de crédito na disciplina "Projeto Final Vision Computer Master".

---

# Introdução

Este documento apresenta o projeto final de pós-graduação desenvolvido pelos autores Celso Rocha de Cunto e Bernardo
Rodrigues Borges Loureiro. O projeto consiste em uma solução completa de Video Analytics para identificação automática
de veículos em fluxos de vídeo, com foco em detecção de veículos, reconhecimento de placas, rastreamento de objetos,
comparação com uma base de veículos cadastrados e geração de eventos em tempo real.

A proposta principal foi construir uma plataforma própria de análise de vídeo, em vez de utilizar uma solução pronta.
Com isso, o projeto demonstra domínio sobre diferentes camadas da aplicação: captura e decodificação de vídeo,
inferência de modelos de inteligência artificial, tracking, OCR, backend, banco de dados, eventos em tempo real e
interface web operacional.

Para fins de demonstração, o cenário escolhido foi a identificação de veículos presentes em listas de interesse, como
veículos procurados, veículos monitorados ou veículos classificados em algum tipo de alerta operacional.

# Contexto e problema

Ambientes que utilizam câmeras de segurança, controle de acesso ou monitoramento urbano costumam gerar grande volume de
imagens e vídeos. A análise manual desses conteúdos é demorada, sujeita a falhas e pouco eficiente em situações que
exigem resposta rápida.

Nesse contexto, sistemas de Video Analytics podem apoiar a operação ao automatizar a identificação de objetos
relevantes, extrair informações visuais e transformar dados de vídeo em eventos estruturados. No caso deste projeto, a
informação principal extraída do vídeo é a detecção de veículos e o reconhecimento de placas, permitindo comparar
automaticamente os veículos observados com uma base previamente cadastrada.

O problema tratado pelo projeto pode ser resumido da seguinte forma: como construir uma solução capaz de processar
fluxos de vídeo em tempo real ou arquivos, identificar veículos, reconhecer placas, verificar se a placa pertence a uma
lista de interesse e disponibilizar o resultado para consulta e monitoramento em uma interface web?

# Objetivo do projeto

O objetivo geral do projeto é desenvolver uma solução ponta a ponta de Video Analytics para identificação de veículos,
implementada principalmente em C#, integrando processamento de vídeo, visão computacional, persistência de eventos e
interface web.

A solução foi projetada para receber fontes de vídeo, processar frames, detectar veículos, rastrear objetos ao longo do
tempo, detectar e ler placas, associar placas aos veículos rastreados, comparar as placas reconhecidas com uma base de
dados e gerar eventos quando houver correspondência com veículos cadastrados ou listas de interesse.

- Receber fontes de vídeo em tempo real, arquivos de vídeo ou dispositivos locais.
- Decodificar frames utilizando FFmpeg.
- Executar modelos ONNX diretamente em C# com ONNX Runtime.
- Detectar veículos e placas em frames de vídeo.
- Executar OCR sobre placas detectadas.
- Rastrear veículos ao longo do tempo com algoritmo baseado em SORT.
- Associar placas reconhecidas aos tracks de veículos.
- Comparar placas com veículos cadastrados e listas de interesse.
- Gerar, persistir e publicar eventos em tempo real.
- Renderizar uma saída de vídeo com overlays visuais.
- Disponibilizar uma aplicação web para cadastro, monitoramento, consulta de eventos e visualização de streams.

# Visão geral da solução

A solução funciona como uma plataforma operacional de análise de vídeo. O usuário cadastra fontes de vídeo, veículos e
listas de interesse. Em seguida, inicia o processamento de uma fonte, que pode ser uma câmera RTSP, um arquivo de vídeo
ou um dispositivo local. A partir desse momento, a pipeline passa a analisar os frames da fonte selecionada.

Durante o processamento, o sistema detecta veículos, mantém um identificador estável para cada veículo por meio de
tracking, identifica possíveis placas, executa OCR e estabiliza a leitura da placa por track. Quando uma placa
reconhecida corresponde a um veículo cadastrado, o sistema gera um evento de negócio, persiste as informações no banco
de dados e publica o evento em tempo real para a interface web.

A interface permite acompanhar eventos, visualizar detalhes, consultar histórico, administrar veículos, organizar listas
de interesse e monitorar fontes de vídeo. Assim, o projeto não se limita à execução de modelos de IA, mas entrega uma
solução completa, com backend, frontend, banco de dados e fluxo operacional.

![Visão geral](./imagens/diagrama-arquitetura.png)

*Figura 1 — Visão geral da solução: câmera ou vídeo de entrada, pipeline de análise, identificação de placa, comparação
com base cadastrada e exibição de eventos na interface web.*

## Componentes principais da solução

Antes de apresentar a arquitetura técnica em detalhes, é importante compreender os principais componentes que formam a
solução. O sistema foi desenvolvido como uma plataforma completa de Video Analytics, composta por módulos responsáveis
por entrada de vídeo, processamento de frames, execução de modelos de inteligência artificial, tracking de objetos,
reconhecimento de placas, comparação com dados cadastrados, geração de eventos e visualização operacional em tempo real.

### Fontes de vídeo

As fontes de vídeo representam a entrada do sistema. A aplicação permite trabalhar com diferentes tipos de origem, como
câmeras RTSP, arquivos de vídeo enviados pelo usuário e dispositivos locais, como webcams. Essa flexibilidade permite
demonstrar o funcionamento da solução tanto em cenários reais, com câmeras conectadas, quanto em testes controlados,
utilizando arquivos de vídeo previamente gravados. A fonte de vídeo é o ponto inicial da pipeline. A partir dela, os
frames são capturados, decodificados e enviados para os estágios seguintes de análise.

### FFmpeg e decodificação dos frames

O FFmpeg é utilizado como componente de apoio para leitura, decodificação e conversão dos vídeos. Ele permite que a
aplicação trabalhe com diferentes formatos, codecs e protocolos de transmissão, abstraindo parte da complexidade
envolvida no tratamento de vídeo. No projeto, o FFmpeg recebe a fonte de vídeo e entrega os frames em um formato
adequado para processamento pela aplicação, como imagens em formato raw `bgr24`. Isso facilita a integração com OpenCV,
com os modelos de inferência e com os demais estágios da pipeline.

A utilização do FFmpeg é importante porque evita a necessidade de implementar manualmente suporte a codecs, protocolos
de streaming e formatos de arquivo, permitindo que o foco do projeto fique na análise inteligente dos frames.

### Pipeline de vídeo

A pipeline de vídeo é o núcleo de processamento da solução. Ela organiza o caminho percorrido por cada frame, desde a
entrada do vídeo até a saída processada. A pipeline conecta fontes, estágios de inferência, estágios de tracking,
estágios de negócio, renderização visual e saída de vídeo. Cada estágio da pipeline possui uma responsabilidade
específica. Essa divisão torna o sistema mais modular, facilita testes isolados, permite substituir componentes no
futuro e melhora a capacidade de identificar gargalos de desempenho.

A pipeline também suporta diferentes modos de execução, como processamento sequencial e processamento paralelo. No modo
paralelo, a inferência e a renderização podem seguir caminhos separados, permitindo melhor aproveitamento dos recursos e
maior fluidez na saída visual. Enquanto no modo sequencial, todos os estágios seguem um caminho único, da entrada até a
saída processada.

### Integração com modelos YOLOv8

A etapa de detecção visual do projeto foi implementada com modelos baseados na arquitetura YOLOv8, utilizados em formato
ONNX e executados diretamente pela aplicação C# por meio do ONNX Runtime. O YOLOv8 foi escolhido por ser uma arquitetura
amplamente utilizada para detecção de objetos em imagens e vídeos, oferecendo bom equilíbrio entre desempenho, precisão
e viabilidade para processamento em tempo real. No contexto do projeto, ele é responsável por localizar objetos
relevantes no frame e retornar informações como classe detectada, confiança da predição e coordenadas da bounding box.

Foram utilizados dois modelos principais de detecção:

* modelo de detecção de veículos;
* modelo de detecção de placas.

O primeiro modelo é responsável por identificar veículos presentes no vídeo. Ele recebe o frame completo como entrada e
retorna as regiões onde veículos foram encontrados. Essas detecções são usadas como base para o estágio de tracking,
permitindo que o sistema acompanhe o mesmo veículo ao longo do tempo.

O segundo modelo é responsável por detectar placas veiculares. Ele também é aplicado sobre o frame completo, e não
apenas sobre o recorte do veículo. Essa decisão foi adotada porque, durante a evolução do projeto, a detecção de placas
apresentou melhor desempenho quando realizada diretamente no frame original. Após a detecção, a placa é associada ao
track do veículo correspondente por meio de critérios espaciais.

A separação entre o modelo de veículos e o modelo de placas torna a solução mais flexível e modular. Cada modelo pode
ser ajustado, substituído ou evoluído de forma independente, sem exigir mudanças profundas na estrutura da pipeline.
Além disso, essa divisão permite tratar cada problema com uma especialização própria: um modelo voltado para objetos
maiores, como veículos, e outro voltado para objetos menores e mais específicos, como placas.

A integração com os modelos YOLOv8 não se limita à execução da inferência. O projeto também implementa as etapas
necessárias de pré-processamento e pós-processamento. Antes da inferência, o frame é redimensionado, normalizado e
adaptado ao formato esperado pelo modelo. Após a execução, a saída do modelo é interpretada, as coordenadas são
convertidas para o tamanho original da imagem, as predições são filtradas por confiança e é aplicada supressão de não
máximos para remover detecções duplicadas.

### ONNX Runtime

O ONNX Runtime é responsável por executar os modelos de inteligência artificial dentro da aplicação. Ele permite
carregar modelos no formato ONNX e realizar inferência utilizando diferentes dispositivos, como CPU, CUDA ou DirectML,
dependendo da configuração disponível.

A integração direta com ONNX Runtime demonstra que a solução não depende de um serviço externo de inferência. O próprio
sistema carrega os modelos, prepara as imagens de entrada, executa a predição e interpreta os resultados gerados.

Esse ponto é relevante porque mostra domínio sobre o ciclo completo de inferência, incluindo pré-processamento, execução
do modelo e pós-processamento das saídas.

### OCR de placas

Após a detecção da placa, o sistema executa OCR para transformar a imagem da placa em texto. Essa etapa é essencial para
que a placa detectada possa ser comparada com a base de veículos cadastrados e com as listas de interesse.

Para essa etapa, foi escolhido o modelo PaddleOCR como referência técnica. O PaddleOCR é uma abordagem consolidada para
reconhecimento óptico de caracteres e normalmente envolve mais de uma etapa de processamento para detectar, orientar e
reconhecer textos em imagens.

No projeto, a implementação do OCR foi realizada manualmente em C#, utilizando ONNX Runtime e implementando o fluxo
completo necessário para leitura das placas. Em vez de depender de uma biblioteca pronta de OCR, foram integradas
manualmente as três redes principais utilizadas na arquitetura do PaddleOCR:

* `DbNet`, responsável pela detecção das regiões de texto;
* `AngleNet`, responsável pela classificação da orientação do texto;
* `CrnnNet`, responsável pelo reconhecimento dos caracteres.

Essa decisão aumentou a complexidade técnica do projeto, mas permitiu maior controle sobre o processo de inferência,
pré-processamento e pós-processamento. A aplicação prepara a imagem da placa, executa as redes ONNX, interpreta as
saídas dos modelos e transforma o resultado em uma leitura textual normalizada.

No contexto do ALPR, o `LicensePlateOcrReader` adapta esse fluxo para o reconhecimento de placas veiculares. Ele recebe
a região da placa detectada, aplica ajustes como recorte, padding e redimensionamento, executa o OCR e retorna o texto
reconhecido juntamente com informações de confiança.

Como a leitura de placas pode ser afetada por baixa resolução, inclinação, reflexo, compressão do vídeo, iluminação
inadequada e movimento do veículo, o sistema não assume que uma única leitura seja suficiente. Por isso, os resultados
de OCR são acumulados e estabilizados por track, reduzindo o impacto de leituras incorretas ocasionais.

Dessa forma, o OCR não funciona apenas como uma etapa isolada de leitura de imagem, mas como parte de um fluxo maior de
ALPR, integrado à detecção de veículos, tracking, associação placa-track, estabilização e matching contra a base
cadastrada.

### Tracking de veículos

O tracking é responsável por manter a identidade de um veículo ao longo do tempo. Em vez de tratar cada detecção como um
objeto novo a cada frame, o sistema associa detecções sucessivas ao mesmo track.

Isso permite acompanhar o mesmo veículo durante sua passagem pela cena, acumular informações ao longo dos frames e
consolidar resultados antes de gerar um evento. O tracking é especialmente importante porque a inferência pode não
ocorrer em todos os frames, e porque veículos podem sofrer pequenas variações de posição, escala e detecção ao longo do
vídeo.

No projeto, o tracking também permite associar a placa reconhecida ao veículo correspondente, preservando o vínculo
entre objeto detectado, placa lida e evento gerado.

### ALPR e associação placa-track

ALPR significa Automatic License Plate Recognition, ou reconhecimento automático de placas. No projeto, o ALPR não é
tratado como uma única etapa, mas como um fluxo composto por detecção de veículo, tracking, detecção de placa,
associação entre placa e track, OCR, estabilização e matching.

Uma decisão importante do projeto foi realizar a detecção de placas no frame completo, e não apenas no recorte do
veículo. Após detectar as placas existentes no frame, o sistema associa cada placa ao track de veículo mais compatível,
usando critérios espaciais. Essa abordagem melhora a flexibilidade da solução e permite que a leitura da placa seja
vinculada ao veículo correto dentro da pipeline.

### Matching com base cadastrada

Após a estabilização da placa, o sistema compara o texto reconhecido com a base de veículos cadastrados. Essa base
contém os veículos de interesse e suas associações com listas, como listas de monitoramento, atenção ou alerta.

O matching é uma etapa de negócio. Ele transforma uma leitura técnica da pipeline em uma informação útil para o usuário.
Quando uma placa reconhecida corresponde a um veículo cadastrado ou a uma lista de interesse, o sistema adiciona essas
informações ao track e permite que elas sejam utilizadas na geração do evento. Para melhorar o desempenho, a comparação
pode ser feita a partir de um cache em memória, evitando consultas ao banco de dados a cada frame processado.

### Geração e publicação de eventos

A geração de eventos é responsável por transformar os resultados da pipeline em registros persistidos e exibíveis. No
projeto, os eventos podem ser gerados quando um track é finalizado, permitindo consolidar as informações observadas ao
longo da passagem do veículo pela cena.

Esse comportamento evita a criação excessiva de eventos repetidos a cada frame. Em vez disso, o sistema gera um evento
mais completo, contendo dados como placa reconhecida, veículo associado, listas de interesse, informações do track,
frame, timestamp e snapshot. Após a geração, o evento é persistido no banco de dados e publicado em tempo real para a
interface web.

### Servidor de mídia e retransmissão RTSP

Além de processar os frames, o sistema também pode gerar uma saída visual com overlays, como caixas delimitadoras,
identificadores de track, placas reconhecidas e informações de match. Essa saída processada é enviada para um servidor
de mídia, como o MediaMTX, por meio de um sink RTSP. O servidor de mídia permite disponibilizar o vídeo processado para
visualização em tempo real, inclusive na interface web.

Esse componente é importante porque separa o processamento da distribuição do vídeo. A aplicação fica responsável por
analisar e renderizar os frames, enquanto o servidor de mídia fica responsável por disponibilizar o stream processado
para consumo.

### Interface web

A interface web é a camada operacional da solução. Por meio dela, o usuário pode cadastrar veículos, criar listas de
interesse, gerenciar fontes de vídeo, iniciar ou parar o processamento, visualizar eventos gerados e acompanhar streams
processados.

Ela torna o projeto mais completo, pois demonstra não apenas a capacidade técnica de processar vídeo, mas também a
aplicação prática desse processamento em uma experiência de uso real. A interface também recebe eventos em tempo real
por Server-Sent Events, permitindo que novos alertas apareçam na tela sem necessidade de atualização manual.

# Demonstração visual do sistema

![Tela Login](./imagens/tela-login.jpeg)

*Figura 2 — Tela de login da aplicação web, utilizada para autenticação dos usuários e acesso às funcionalidades
protegidas.*

## Cadastro de veículos

A tela de veículos permite cadastrar placas, marca, modelo e cor. Esses dados formam a base utilizada pelo sistema para
comparar as placas reconhecidas na pipeline de vídeo.

![Tela Cadastro de Veículos](./imagens/tela-cadastro-veiculos.jpeg)

*Figura 4 — Tela de cadastro e consulta de veículos monitorados, contendo placa, marca, modelo, cor e vínculos com
listas de interesse.*

## Listas de interesse

As listas de interesse agrupam veículos por finalidade operacional. Uma lista pode representar veículos procurados,
veículos autorizados, veículos monitorados ou qualquer outra classificação definida pelo domínio da aplicação.

![Tela Listas de Interesse](./imagens/tela-cadastro-listas.jpeg)

![Tela Detalhe Listas de Interesse](./imagens/tela-detalhe-listas.jpeg)

*Figura 5 — Tela de cadastro de listas de interesse, com classificação da lista e associação de veículos cadastrados.*

## Fontes de vídeo

A tela de fontes de vídeo permite cadastrar câmeras RTSP, arquivos de vídeo ou dispositivos locais. Também permite
iniciar e parar o processamento de cada fonte.

![Tela Fontes de Vídeo](./imagens/tela-fontes-de-video.jpeg)

*Figura 6 — Tela de fontes de vídeo, permitindo cadastrar, editar, iniciar e parar o processamento de câmeras, arquivos
ou dispositivos locais.*

## Video Wall

O Video Wall permite montar uma grade de visualização com os streams processados. Cada posição da grade pode receber uma
fonte de vídeo e exibir a saída com overlays visuais.

![Tela Video Wall](./imagens/tela-video-wall.jpeg)

*Figura 7 — Video Wall com grade de monitoramento e visualização dos streams processados com overlays.*

## Eventos de veículos

A tela de eventos exibe os resultados gerados pela pipeline. Cada evento pode conter snapshot, placa reconhecida,
veículo associado, fonte de vídeo, classificação e dados do track.

![Tela Eventos de Veículos](./imagens/tela-eventos.jpeg)

*Figura 8 — Tela de eventos de veículos, exibindo os alertas gerados pela identificação automática de placas.*

## Detalhe do evento

O detalhe do evento permite visualizar informações completas sobre uma detecção, incluindo dados técnicos, metadados do
track, resultado do matching e listas de interesse correspondentes.

![Tela Detalhe Eventos de Veículos](./imagens/tela-evento-detalhe.jpeg)

*Figura 9 — Detalhe do evento de veículo, com informações de match, placa reconhecida, fonte, track e metadados
persistidos.*

# Fluxo funcional da aplicação

Antes de entrar no fluxo técnico, é importante compreender o comportamento funcional da aplicação do ponto de vista do
usuário e do negócio.

O sistema segue um fluxo simples: o usuário cadastra os dados necessários, inicia uma fonte de vídeo, a pipeline
processa os frames e os eventos gerados são exibidos em tempo real na aplicação web.

```text
Usuário cadastra veículos e listas de interesse
   ↓
Usuário cadastra ou seleciona uma fonte de vídeo
   ↓
Usuário inicia o processamento da fonte
   ↓
Sistema detecta veículos no vídeo
   ↓
Sistema detecta e reconhece placas
   ↓
Sistema compara a placa com a base cadastrada
   ↓
Sistema gera um evento quando o track é finalizado
   ↓
Interface web recebe e exibe o evento em tempo real
```

![Diagrama funcional](./imagens/diagrama-fluxo-funcional.png)

*Figura 10 — Fluxo funcional simplificado da solução, desde o cadastro inicial até a exibição do evento em tempo real.*

---

# Detalhamento técnico

Como o código fonte do projeto não foi liberado, pois ele se tornará parte de uma solução proprietária de uma empresa,
abaixo será feito um detalhamento bem técnico de toda a arquitetura e componentes do sistema.

# Arquitetura geral

A solução foi organizada em camadas, seguindo uma separação próxima de Clean Architecture. Essa organização reduz o
acoplamento entre domínio, aplicação, infraestrutura, API e biblioteca de vídeo.

A biblioteca de vídeo foi mantida separada do domínio específico de veículos procurados. Dessa forma, os
componentes de pipeline, inferência, tracking e renderização podem ser reutilizados em outros cenários de Video
Analytics.

```text
VideoAnalyzer.Api
    Camada HTTP, endpoints Minimal API, middleware, OpenAPI, autenticação e SSE.

VideoAnalyzer.Application
    Casos de uso, contratos, validações, dispatcher, pipeline manager e integração entre domínio e vídeo.

VideoAnalyzer.Domain
    Entidades, regras de negócio, value objects e erros de domínio.

VideoAnalyzer.Infrastructure
    EF Core, PostgreSQL, autenticação, autorização, storage, jobs e serviços externos.

VideoAnalyzer
    Biblioteca técnica de vídeo, inferência, tracking, FFmpeg, OCR, pipeline e renderização.

VideoAnalyzer.Common
    Primitives compartilhados, Result, Error, exceções e contratos base.
```

![Arquitetura API](./imagens/arquitetura-api.png)

*Figura 11 — Arquitetura em camadas da solução, destacando a separação entre API, aplicação, domínio, infraestrutura e
biblioteca técnica de vídeo.*

# Escopo funcional

O escopo funcional do projeto pode ser dividido em três grandes áreas: processamento de vídeo, inferência e visão
computacional, e aplicação de negócio.

## Processamento de vídeo

A área de processamento de vídeo é responsável por capturar frames, executar estágios da pipeline de processamento,
manter estado temporário da pipeline, renderizar os objetos detectados e entregar o resultado processado para uma saída
de vídeo.

- VideoPipeline
- VideoPipelineBuilder
- IVideoSource
- IVideoSink
- IPipelineStage
- PipelineObjectStore
- PipelineMetricsCollector
- VideoPipelineManager

## Inferência de modelos e visão computacional

A área de inferência e visão computacional executa modelos ONNX e transforma entradas e saídas dos modelos em objetos
concretos, como detecções, bounding boxes, OCR e tracks. Também foi implementado um algoritmo de tracking baseado no
SORT.

- OrtHandler<TOutput>
- YoloV8
- PaddleOcr
- VehicleDetector
- LicensePlateDetector
- LicensePlateOcrReader
- InferencePool<T>
- SortTracker
- KalmanTrack
- KalmanFilter
- LAPJV

## Aplicação de negócio

A aplicação de negócio demonstra como os resultados da pipeline podem ser utilizados em um caso real. Neste projeto, o
domínio escolhido foi a identificação de veículos cadastrados e pertencentes a listas de interesse.

- Vehicle
- Watchlist
- WatchlistVehicle
- VideoSource
- VideoDetectionEvent
- VehicleEvent
- VehicleMatcher
- VideoEventSink
- API REST de veículos, listas, fontes de vídeo e eventos

# Fluxo técnico completo da solução

O fluxo técnico descreve como os componentes internos se relacionam durante o processamento de uma fonte de vídeo. Cada
frame percorre uma pipeline composta por estágios independentes. Os estágios de inferência produzem payloads
intermediários, como detecções, tracks e resultados de OCR, que são armazenados no PipelineObjectStore para serem
consumidos por etapas posteriores.

```text
Usuário/API
   ↓
VideoPipelineManager
   ↓
VideoPipeline
   ↓
VehicleDetectionStage
   ↓
TrackStage
   ↓
TrackLicensePlateRecognitionStage
   ↓
VehicleTrackAttributeStage
   ↓
VehicleMatchStage
   ↓
EventPublishStage
   ↓
VideoEventSink
   ↓
DefaultOverlayRenderStage
   ↓
RtspVideoSink
```

![Diagrama fluxo pipeline](./imagens/diagrama-pipeline.png)

*Figura 12 — Fluxo técnico completo da pipeline, mostrando os principais estágios desde a origem do vídeo até a
publicação do evento e retransmissão do stream processado.*

# Camada de API

A camada VideoAnalyzer.Api expõe a aplicação por meio de Minimal APIs do ASP.NET Core. Ela é responsável por configurar
middleware, autenticação, autorização, documentação OpenAPI, endpoints, tratamento global de exceções e integração com
os serviços das demais camadas.

A API também disponibiliza snapshots estáticos em /api/snapshots e valida a existência de FFmpeg e FFprobe na
inicialização da aplicação.

- Configuração de Serilog.
- Registro dos serviços de Application e Infrastructure.
- Configuração de CORS.
- Tratamento global de exceções.
- Autenticação e autorização.
- Mapeamento de endpoints.
- Documentação OpenAPI/Scalar em ambiente de desenvolvimento.
- Serviço de snapshots estáticos.
- Validação de FFmpeg e FFprobe.

## Principais grupos de endpoints

Os endpoints foram organizados por recurso, facilitando a manutenção e a navegação pela API.

- Autenticação: token JWT, refresh token e login.
- Usuários, papéis e permissões: cadastro, consulta e controle de autorização.
- Veículos: criação, edição, consulta e remoção de veículos cadastrados.
- Listas de interesse: criação, edição, remoção e associação de veículos.
- Fontes de vídeo: cadastro, edição, upload de arquivos, listagem de dispositivos, início e parada de processamento.
- Eventos: consulta de eventos persistidos, eventos de veículos e stream em tempo real via Server-Sent Events.

# Camada Application

A camada Application contém os casos de uso da aplicação. Os endpoints não acessam diretamente o banco de dados ou as
entidades de domínio; eles criam comandos ou queries e os enviam para um dispatcher próprio.

O projeto implementa uma abordagem CQS com contratos próprios. Essa decisão demonstra controle
sobre a infraestrutura de aplicação e permite aplicar comportamentos transversais ao redor dos handlers.

- ICommand
- IQuery
- ICommandHandler
- IQueryHandler
- IPipelineBehavior
- IDispatcher
- IPublisher

## Organização por funcionalidades

Os casos de uso são organizados por funcionalidade, favorecendo a leitura por fluxo de negócio em vez de uma divisão
puramente técnica.

```text
Application/Features/Auth
Application/Features/Users
Application/Features/Roles
Application/Features/Permissions
Application/Features/Vehicles
Application/Features/Watchlists
Application/Features/VideoSources
Application/Features/VideoEvents
Application/Features/DeepLearning
```

## VideoPipelineManager

O VideoPipelineManager é o componente que conecta a aplicação de negócio à biblioteca técnica de vídeo. Ele inicia e
para pipelines, controla fontes ativas, cria tokens de cancelamento, monta sources, sinks e estágios, além de
compartilhar pools de inferência entre múltiplas pipelines.

O compartilhamento de pools de inferênica é importante porque modelos ONNX podem consumir memória e processamento de
forma
significativa. Em vez de cada câmera carregar seus próprios modelos, o manager mantém um conjunto controlado de
instâncias reutilizáveis. Isso é ainda mais importante quando o processamento é realizado pela GPU, pois o pool garante
que o uso dela seja otimizado mesmo em um cenário de alta carga com várias threads.

- Iniciar e parar pipelines de vídeo.
- Reiniciar fontes marcadas como Starting ou Running após inicialização.
- Construir source, sink e estágios de processamento.
- Criar pools compartilhados de VehicleDetector, LicensePlateDetector e LicensePlateOcrReader.
- Monitorar métricas periodicamente.
- Atualizar status das fontes para Running, Awaiting ou Failed.

# Camada Domain

A camada Domain concentra as entidades e regras essenciais do negócio. Ela representa os conceitos principais da
aplicação: veículos, listas de interesse, fontes de vídeo, eventos técnicos e eventos de negócio.

## Vehicle

A entidade Vehicle representa um veículo cadastrado na aplicação. A placa é normalizada por LicensePlateNormalizer para
garantir comparações consistentes durante o matching.

- LicensePlate
- NormalizedLicensePlate
- Make
- Model
- Color

## Watchlist

A entidade Watchlist representa uma lista de interesse. Ela possui nome, descrição, classificação e vínculos com
veículos. O método AddVehicle evita duplicidade de veículos na mesma lista.

- Name
- Description
- Type
- Vehicles

## VideoSource

A entidade VideoSource representa uma fonte processável pela pipeline. Ela pode ser um stream RTSP, um arquivo de vídeo
ou um dispositivo local. Também mantém o estado operacional da fonte.

- Aguardando processamento.
- Iniciando.
- Rodando.
- Falha.

## VideoDetectionEvent e VehicleEvent

VideoDetectionEvent representa o evento técnico gerado pela pipeline, preservando dados de detecção, frame, timestamp,
label, track id, confiança, bounding box, metadados, histórico e snapshot.

VehicleEvent representa o evento de negócio relacionado a veículo. Ele pode estar vinculado a uma fonte de vídeo, a um
evento técnico, a um veículo cadastrado, a uma placa reconhecida e a uma ou mais listas de interesse.

Essa separação é importante porque preserva o dado técnico bruto e, ao mesmo tempo, oferece uma visão de negócio mais
amigável para consulta e apresentação.

# Camada Infrastructure

A camada Infrastructure implementa detalhes externos, persistência, autenticação, autorização, storage local, jobs e
serviços em background.

## EF Core e PostgreSQL

O projeto usa EF Core com suporte a PostgreSQL. A seleção do provider é feita por configuração, permitindo executar a
aplicação com banco em memória ou com Npgsql.

- Users
- Roles
- Permissions
- VideoSources
- Vehicles
- Watchlists
- WatchlistVehicles
- VideoDetectionEvents
- VehicleEvents
- VehicleEventWatchlistMatches
- Files
- ScheduledCommands

## Interceptors

Os interceptors são utilizados para preencher dados de auditoria, despachar domain events e criar comandos agendados a
partir de eventos de domínio. Essa abordagem mantém os handlers mais simples e organiza os efeitos secundários de regras
de domínio.

## Autenticação e autorização

A autenticação utiliza JWT Bearer, e a autorização utiliza policies baseadas em permissões. O token contém permissões
customizadas, que são verificadas por handlers de autorização.

- TokenProvider
- PasswordHasher
- CurrentUserService
- AppAuthorizationService
- PermissionAuthorizationHandler
- PermissionAuthorizationPolicyProvider
- HasPermissionAttribute

## Storage local e jobs

O storage local é utilizado para arquivos enviados e snapshots de eventos. Os snapshots são salvos no diretório
snapshots e expostos pela API em /api/snapshots.

A infraestrutura também inclui serviços em background para reiniciar pipelines, aquecer o cache do matcher de veículos e
atualizar os dados utilizados no matching.

- VideoPipelineRestartService
- VehicleMatcherWarmupService
- VehicleMatcherRefreshService

# Biblioteca de análise de vídeo

A biblioteca VideoAnalyzer é o núcleo técnico da solução. Ela contém a implementação dos principais componentes de Video
Analytics, incluindo fontes de vídeo, saídas, frames, metadata, pipeline, inferência, OCR, tracking, renderização e
métricas.

As principais bibliotecas utilizadas foram:

- OpenCV: processamento de imagens
- FFmpeg: decodificação e codificação de streams e vídeos
- ONNXRuntime: inferência de modelos ONNX com suporte a CPU e GPU Nvidia usando CUDA

## VideoFrame e VideoMetadata

VideoFrame representa um frame trafegando pela pipeline. Ele contém índice, timestamps, imagem original em Mat, imagem
renderizada opcional e controle de referência para descarte seguro.

VideoMetadata descreve largura original, altura original, dimensões alvo e FPS, informações utilizadas por sources,
sinks, FFmpeg e pipeline.

## Fontes de vídeo

As fontes de vídeo implementam o contrato IVideoSource e padronizam a entrega de frames para a pipeline.

- RtspVideoSource: leitura de streams RTSP usando FFmpeg, transporte TCP, baixa latência e saída raw bgr24.
- FileVideoSource: leitura de arquivos locais, suporte a modo real-time e vídeos de teste.
- DeviceVideoSource: captura de dispositivos locais, como webcams.

## Saídas de vídeo

As saídas de vídeo implementam o contrato IVideoSink e recebem frames processados pela pipeline.

- RtspVideoSink: retransmite o vídeo processado via RTSP usando FFmpeg e MediaMTX.
- FileVideoSink: grava o resultado processado em arquivo.
- NullVideoSink: permite executar a pipeline sem produzir uma saída visual.

# VideoPipeline

VideoPipeline é o motor de execução do processamento de vídeo. Ele conecta source, estágios de inferência, estágios de
renderização e sink. A pipeline pode rodar em modo sequencial ou paralelo.

## Execução sequencial e paralela

No modo sequencial, cada frame passa por source, inferência, renderização e sink em ordem. Esse modo é mais simples e
útil para testes e validação.

No modo paralelo, a inferência e a renderização são separadas em tarefas diferentes. Isso permite executar inferência em
uma cadência menor que o FPS original, enquanto a renderização continua consumindo frames para manter uma saída fluida.

```text
Modo sequencial:
source -> inference -> render -> sink

Modo paralelo:
source
  |-> inference channel -> inference stages
  |                                 |
  |-> draw channel      -> render stages -> sink
```

![Diagrama Modo Pipeline](./imagens/diagrama-modo-pipeline.png)

*Figura 13 — Comparação entre execução sequencial e execução paralela da pipeline de vídeo.*

## Canais e backpressure

A pipeline usa System.Threading.Channels para conectar etapas. O controle de backpressure é essencial em vídeo em tempo
real, porque atrasar demais a saída pode ser pior do que descartar frames.

- WaitForSpace: espera espaço no canal.
- DropOldest: descarta o frame mais antigo quando o canal está cheio.
- DropNewest: descarta o frame mais novo quando o canal está cheio.

## FrameProcessingMode

FrameProcessingMode controla a cadência de inferência. A pipeline calcula o intervalo de frames com base no FPS da
fonte.

```text
Realtime -> aproximadamente 15 FPS de inferência
Quality  -> aproximadamente 10 FPS de inferência
Balanced -> aproximadamente 6 FPS de inferência
Speed    -> aproximadamente 3 FPS de inferência

Exemplo para uma fonte de 30 FPS:
Realtime -> processa a cada 2 frames
Quality  -> processa a cada 3 frames
Balanced -> processa a cada 5 frames
Speed    -> processa a cada 10 frames
```

## PipelineObjectStore e métricas

PipelineObjectStore armazena resultados intermediários por tipo e frame. Esse componente resolve o desalinhamento
natural entre inferência e renderização, permitindo recuperar payloads alinhados ou recentes.

PipelineMetricsCollector mede frames decodificados, frames agendados para inferência, frames descartados, latências,
tempos de inferência e renderização, esperas por backpressure e erros por componente.

# Estágios da pipeline de veículos

A pipeline de veículos foi dividida em estágios independentes. Essa separação facilita testes isolados, medição de
gargalos, substituição de modelos e evolução do comportamento da solução.

## VehicleDetectionStage

Executa a detecção de veículos no frame completo utilizando VehicleDetector, internamente baseado em YOLOv8, e grava o
resultado como DetectionPayload no PipelineObjectStore.

## TrackStage

Lê as detecções de veículos, atualiza o tracker, produz TrackPayload e controla o ciclo de vida dos tracks. Parâmetros
como maxTrackHistory, maxAgeNotMatched, costThreshold, minIouForMatch e sourceFps influenciam o comportamento do
rastreamento.

## TrackLicensePlateRecognitionStage

Lê os tracks atuais, detecta placas no frame completo, associa a melhor placa a cada bounding box de veículo, controla
cooldown de OCR e executa OCR quando necessário.

Uma decisão técnica importante foi detectar placas no frame inteiro, e não apenas no recorte do veículo. Nos testes do
projeto, o detector de placas apresentou melhor desempenho quando recebeu a imagem completa.

## VehicleTrackAttributeStage

Consolida resultados de OCR por track, aplica regra de estabilidade e anexa a placa estável como metadado do track. Essa
etapa evita que uma leitura isolada e incorreta substitua imediatamente uma leitura mais confiável.

## VehicleMatchStage

Lê a placa estabilizada do track, consulta IVehicleMatcher e anexa metadados de match ao track, como id do veículo
cadastrado, placa encontrada e listas de interesse associadas.

## EventPublishStage e DefaultOverlayRenderStage

EventPublishStage transforma tracks em eventos. No fluxo configurado para demonstração, o modo utilizado é TrackStopped,
publicando o evento quando o track deixa de ser observado. Isso permite gerar um evento consolidado com informações
finais do track, histórico e snapshot.

DefaultOverlayRenderStage desenha bounding boxes, track id, labels, confiança e metadados exibíveis, como placa
estabilizada, match com cadastro e classificação do evento.

# Inferência ONNX em C#

Um dos pontos centrais do projeto é a execução de inferência diretamente em C# usando ONNX Runtime. Em vez de depender
de um serviço externo de IA, a aplicação carrega e executa os modelos no próprio processo, com controle sobre
pré-processamento, pós-processamento, dispositivo de execução e descarte seguro de recursos.

## OrtHandler<TOutput>

OrtHandler<TOutput> é a classe base para modelos ONNX. Ela carrega a InferenceSession, configura SessionOptions,
seleciona o execution provider, valida entradas, cria OrtValue, executa inferência, delega pré-processamento e
pós-processamento, controla descarte seguro e aguarda inferências em andamento antes de liberar a sessão.

- CPU
- CUDA
- DirectML

## YoloV8, VehicleDetector e LicensePlateDetector

YoloV8 especializa OrtHandler<List<Detection>> e implementa o pré-processamento e pós-processamento necessários para
modelos YOLO. O pré-processamento inclui validação da imagem, redimensionamento com proporção, letterbox, conversão de
canais e normalização de pixels. O pós-processamento interpreta a saída do modelo, remove padding, reescala coordenadas,
calcula confiança e aplica NMS por classe.

VehicleDetector encapsula o modelo de detecção de veículos e converte saídas em VehicleDetection. LicensePlateDetector
encapsula o modelo de detecção de placas e rotula as detecções como license_plate.

## PaddleOCR e leitura de placas

O OCR foi implementado com componentes inspirados na arquitetura PaddleOCR, incluindo DbNet para detecção de texto,
AngleNet para classificação de orientação e CrnnNet para reconhecimento de caracteres.

LicensePlateOcrReader adapta o OCR ao domínio de placas, aplicando padding ao bounding box da placa, recortando a
região, redimensionando mantendo proporção, executando OCR, normalizando o texto e calculando a confiança média dos
caracteres.

# InferencePool

InferencePool<T> é um pool genérico para objetos descartáveis de inferência. Seu objetivo é limitar concorrência,
reutilizar instâncias de modelos, evitar carregamentos repetidos e permitir compartilhamento entre múltiplas pipelines.

O pool utiliza Channel<T> internamente. Quando todas as instâncias estão em uso, novas chamadas aguardam até que uma
instância seja devolvida. Essa estratégia é especialmente importante quando a execução utiliza GPU, pois múltiplas
inferências simultâneas podem causar queda de desempenho ou falta de memória.

```text
pool cria N instâncias
   ↓
stage chama RentAsync
   ↓
pool entrega uma instância disponível
   ↓
stage executa inferência
   ↓
lease.Dispose devolve a instância ao pool
```

# Tracking de objetos

O tracking foi implementado no namespace VideoAnalyzer.Trackers. O tracker recebe detecções em frames sucessivos e tenta
manter um identificador estável para cada veículo observado.

```text
detecções atuais
   ↓
predição dos tracks existentes
   ↓
cálculo da matriz de custo
   ↓
associação detecção-track com LAPJV
   ↓
atualização dos tracks associados
   ↓
criação de novos tracks para detecções não associadas
   ↓
remoção de tracks antigos
```

![Diagrama do algoritmo de tracking](./imagens/diagrama-fluxo-tracking.png)

*Figura 16 — Fluxo do algoritmo de tracking, combinando predição, matriz de custo, associação e atualização dos tracks.*

## Kalman Filter, matriz de custo e LAPJV

O filtro de Kalman é utilizado para prever a posição futura de um objeto com base no estado anterior. Ele suaviza o
movimento, permite tolerar detecções ausentes por alguns frames e melhora a associação quando a inferência não roda em
todos os frames.

A matriz de custo combina IoU, penalidade por track coasting, consistência de movimento, penalidades geométricas e
regras de hard reject. O algoritmo LAPJV resolve o problema de atribuição entre tracks e detecções, buscando uma
combinação globalmente melhor do que uma associação gulosa simples.

# ALPR: reconhecimento automático de placas

ALPR significa Automatic License Plate Recognition. No projeto, o ALPR foi dividido em etapas para melhorar a
confiabilidade da leitura e permitir controle sobre cada parte do processo.

```text
detecção de veículo
   ↓
tracking do veículo
   ↓
detecção de placa no frame completo
   ↓
associação placa-track
   ↓
OCR da placa
   ↓
estabilização por track
   ↓
match contra cadastro
```

![Diagrama do fluxo de ALPR](./imagens/diagrama-alpr.png)

*Figura 17 — Fluxo de ALPR utilizado no projeto, desde a detecção do veículo até o matching contra a base cadastrada.*

## Detecção de placa no frame completo

Durante a evolução da pipeline, foi observado que o detector de placas apresentou melhor resultado quando recebeu o
frame completo. Por esse motivo, o projeto detecta todas as placas globalmente e depois associa cada placa ao track de
veículo correspondente usando relação espacial entre bounding boxes.

A associação considera o quanto a placa está contida dentro do bounding box do veículo e utiliza um valor mínimo
configurado por MinPlateInTrackRatio.

## Controle de OCR e estabilização

OCR é uma etapa custosa e sensível a ruído. O sistema controla quando executar OCR por meio de cooldown entre
tentativas, número mínimo de votos para considerar uma placa estável, intervalo de refresh para tracks estáveis e mínimo
de inserção da placa dentro do track.

O sistema não assume que uma única leitura de OCR seja suficiente. O estado por track acumula leituras e aplica regra de
estabilidade, reduzindo falsos positivos causados por leituras isoladas.

# Matching com veículos cadastrados

O matching é feito por IVehicleMatcher, implementado por VehicleMatcher. Antes da comparação, a placa é normalizada por
LicensePlateNormalizer, evitando divergências causadas por letras minúsculas, espaços, separadores ou formatos
diferentes.

VehicleMatcher mantém um índice imutável em memória no formato NormalizedLicensePlate -> VehicleMatcherRecord. Isso
permite lookup rápido e evita consulta ao banco a cada frame processado.

## Atualização do cache

Serviços assíncronos cuidam do aquecimento e atualização do cache, incluindo registros modificados, registros removidos
e informações de listas de interesse. Essa estratégia mantém a pipeline preparada para comparar placas durante o
processamento sem sobrecarregar o banco de dados.

# Eventos e persistência

EventPublishStage converte tracks em eventos. O projeto suporta eventos como detection.observed e track.stopped. No
fluxo da demonstração, o foco está em track.stopped, representando um objeto observado durante um período e que depois
deixou de aparecer.

## Envelope de evento

Cada evento é encapsulado com EventId, EventType, SchemaVersion, PipelineId, OccurredAt, Source, headers e payload. Esse
envelope facilita versionamento, rastreabilidade e persistência.

## Snapshots e VideoEventSink

O sistema pode salvar uma imagem do frame associado ao evento. Com SnapshotAtStop = LastFrame e EnableFrameSnapshot =
true, quando um track é finalizado o sistema armazena uma imagem do último frame conhecido daquele objeto.

VideoEventSink recebe eventos da pipeline, converte VideoEvent em VideoDetectionEvent, extrai metadados de veículo, cria
VehicleEvent, vincula o evento de veículo ao evento técnico, persiste no banco e publica resumo por SSE.

## QueuedRetryEventSink

O sink de eventos possui uma camada de fila e retry para evitar perda de eventos em falhas transitórias, isolar a
pipeline de falhas momentâneas de persistência e registrar tentativas e descartes.

# Renderização e saída visual

A renderização visual é produzida por DefaultOverlayRenderStage. Ele desenha bounding boxes, track id, label, confiança
e metadados exibíveis, como placa estabilizada, placa encontrada no cadastro, match com lista de interesse e
classificação do evento.

Quando a saída é RTSP, o FFmpeg codifica os frames renderizados e publica o stream processado em um servidor como
MediaMTX. Esse servidor é muito importante para gerenciar acesso simultâneo as fluxos de vídeo processados na interface
web e evitar gargalos.

<img alt="Video processado" src="./imagens/video-sample.png" height="200"/><img alt="Video processado 2" src="./imagens/video-sample-2.png" height="200"/>

*Figura 19 — Exemplo de vídeo processado com overlay visual contendo bounding box, track id, placa e informações de
match.*

# Gerenciamento de fontes de vídeo

O ciclo de vida das fontes de vídeo é controlado pela API e pelo VideoPipelineManager. O usuário pode iniciar e parar o
processamento de uma fonte por meio dos endpoints da API ou da interface web.

```text
Início:
POST /api/video-sources/{id}/start
   ↓
StartVideoSource handler
   ↓
VideoPipelineManager.Start
   ↓
Criação de source, sink e stages
   ↓
pipeline.RunAsync(PipelineMode.Parallel)
   ↓
status = Running

Parada:
POST /api/video-sources/{id}/stop
   ↓
StopVideoSource handler
   ↓
VideoPipelineManager.StopAsync
   ↓
Cancelamento do token da pipeline
   ↓
Dispose dos recursos
```

# Banco de dados

O banco de dados armazena tanto dados administrativos quanto dados da demonstração. As entidades principais incluem
usuários, papéis, permissões, fontes de vídeo, veículos, listas de interesse, eventos técnicos, eventos de veículo,
arquivos e comandos agendados.

![Diagrama do banco de dados](./imagens/diagrama-banco.png)

*Figura 20 — Modelo relacional simplificado com as principais entidades do banco de dados e seus relacionamentos.*

# Configuração e execução local

A aplicação utiliza arquivos de configuração para definir banco de dados, conexão PostgreSQL, JWT, pipeline de vídeo,
uso de hardware, dispositivo ONNX, servidor RTSP e tamanho dos pools de inferência.

```text
Exemplo de configuração da pipeline:

"VideoPipeline": {
  "HardwareAccelerationMode": "Cpu",
  "OrtDevice": "Cuda",
  "MediaMtxUrl": "rtsp://127.0.0.1:8554",
  "PoolSize": 1
}

Comandos principais:

dotnet build VideoAnalyzer.Api.slnx
dotnet test test/VideoAnalyzer.UnitTest/VideoAnalyzer.UnitTest.csproj
dotnet test test/VideoAnalyzer.Api.IntegrationTest/VideoAnalyzer.Api.IntegrationTest.csproj
dotnet run --project src/VideoAnalyzer.Api/VideoAnalyzer.Api.csproj
docker compose -f compose.yaml up -d
```

# Projeto web

O projeto também possui uma aplicação web em Angular, utilizada como interface operacional para consumir a API,
administrar cadastros, acompanhar eventos e visualizar streams processados.

A arquitetura do front-end segue uma organização por features. As telas ficam em src/app/features, os serviços de API em
src/app/core/services, os modelos em src/app/core/models, componentes reutilizáveis em src/app/shared e o shell da
aplicação em src/app/core/app-shell.

- Angular 19.
- Nx como workspace e build runner.
- Angular Material e Angular CDK.
- Tailwind CSS.
- RxJS e Angular Signals.
- Chart.js/ng2-charts.
- Interceptors HTTP para autenticação e tratamento de erros.
- Guards de rota para proteger telas autenticadas e área administrativa.

## Principais telas do front-end

As principais funcionalidades do front-end incluem login, dashboard, fontes de vídeo, arquivos de vídeo, Video Wall,
veículos, listas de interesse, eventos de veículos, detalhe do evento e administração de usuários, papéis e permissões.

- Login e troca de senha.
- Dashboard.
- Fontes de vídeo.
- Arquivos de vídeo.
- Video Wall.
- Veículos.
- Listas de interesse.
- Eventos de veículos.
- Detalhe do evento.
- Administração.

## Eventos em tempo real no front-end

A tela de eventos possui integração em tempo real com o endpoint GET /api/events/stream usando Server-Sent Events. O
serviço SseStreamService abre uma conexão persistente com o servidor, interpreta mensagens SSE e transforma os dados
recebidos em eventos exibidos na tela.

Quando um novo evento chega pelo stream, o front-end valida se ele respeita os filtros ativos e o insere no topo da
lista sem exigir recarregamento manual.

# Testes

O projeto possui testes unitários e de integração. Os testes unitários cobrem componentes técnicos e regras isoladas,
enquanto os testes de integração validam o comportamento da API, banco, middleware e fluxos de negócio.

## Testes unitários

- Inferência.
- OCR.
- Pipeline de vídeo.
- PipelineObjectStore.
- Tracking.
- Pools de inferência.
- Publicação de eventos.
- Snapshots.
- Retry de event sink.
- Pipeline de detecção veicular.

## Testes de integração

- Usuários.
- Veículos.
- Watchlists.
- Eventos de veículo.
- Matcher de veículos.
- APIs com banco e middleware.

# Decisões técnicas relevantes

Algumas decisões técnicas foram essenciais para demonstrar domínio sobre a construção da solução e justificar a
arquitetura adotada.

## Implementar pipeline própria em C#

Em vez de usar uma plataforma pronta de Video Analytics, o projeto implementa source, sink, gerenciamento de frames,
pipeline sequencial, pipeline paralela, canais, backpressure, store de payloads, estágios de inferência, renderização e
métricas. Essa escolha aumenta a complexidade, mas demonstra controle sobre processamento de vídeo em baixo nível.

## Usar FFmpeg como adaptador de vídeo

FFmpeg foi utilizado para lidar com codecs, RTSP, arquivos e dispositivos. A aplicação recebe frames raw em bgr24, o que
simplifica o processamento com OpenCV e ONNX.

## Usar ONNX Runtime diretamente

Os modelos são carregados e executados pela própria aplicação. O projeto implementa pré-processamento e
pós-processamento, incluindo letterbox, normalização, interpretação de saída YOLO, NMS e OCR pipeline.

## Separar detecção, tracking, ALPR e matching

A separação da pipeline em estágios facilita medição de gargalos, substituição de modelos, testes isolados, evolução da
arquitetura, compartilhamento de inferência e ajustes de comportamento.

## Publicar evento no fim do track

Publicar no track.stopped evita gerar um evento a cada frame. O sistema consolida informações do track antes de
persistir o evento, reduzindo ruído e tornando o resultado mais útil para consulta.

# Resultados obtidos

Como resultado, foi construída uma solução funcional de Video Analytics capaz de processar fontes de vídeo, detectar
veículos, reconhecer placas, associar placas a tracks, comparar com uma base cadastrada, gerar eventos, persistir dados
e exibir alertas em tempo real na interface web.

O projeto demonstra a integração de diferentes áreas técnicas: visão computacional, processamento de vídeo, backend,
banco de dados, arquitetura de software, mensageria em tempo real e desenvolvimento web. A solução também evidencia
preocupações com desempenho, reutilização de recursos, separação de responsabilidades e extensibilidade.

![Tela Eventos](./imagens/tela-eventos.jpeg)

*Figura 21 — Exemplo de resultado final da solução, mostrando evento gerado, snapshot, placa reconhecida e informações
do veículo associado.*

# Limitações conhecidas

Como projeto acadêmico e demonstrativo, a solução possui limitações naturais relacionadas principalmente à qualidade dos
modelos, às condições do vídeo e ao dimensionamento de recursos computacionais.

- A precisão depende dos modelos ONNX utilizados para detecção de veículos, detecção de placas e OCR.
- O tracking pode sofrer em cenas complexas, como oclusão, sobreposição de veículos, baixa taxa de inferência ou FPS
  irregular.
- O OCR é sensível a blur, reflexos, ângulo da placa, baixa resolução, compressão do vídeo e placas parcialmente
  ocultas.
- A operação com múltiplas câmeras depende de GPU, CPU, memória, FPS, resolução e tamanho dos pools de inferência.
- A solução ainda pode evoluir em métricas operacionais, calibração por câmera, regras por região e modelos
  especializados para o domínio local.

# Possíveis evoluções

O projeto possui potencial de evolução tanto na camada técnica quanto na camada de produto. As melhorias futuras podem
tornar a solução mais robusta, observável e adaptável a cenários reais de operação.

- Adicionar etapa de deduplicação de detecções antes do tracker.
- Adicionar métricas exportáveis via Prometheus ou OpenTelemetry.
- Criar dashboard operacional com saúde das pipelines.
- Adicionar configuração individual por câmera.
- Permitir modelos diferentes por fonte.
- Persistir métricas de pipeline.
- Adicionar calibração de regiões de interesse.
- Suportar zonas proibidas e regras temporais.
- Melhorar merge e supressão de tracks duplicados.
- Treinar modelos específicos para o domínio local.
- Adicionar fila externa para eventos.
- Adicionar auditoria visual de frames e eventos.
- Evoluir o dashboard web com métricas operacionais.
- Adicionar notificações visuais no front-end para alertas recebidos via SSE.

# Conclusão

O projeto desenvolvido demonstrou a construção de uma solução completa de Video Analytics aplicada à identificação
automática de veículos e placas em fluxos de vídeo. A proposta foi além da simples utilização de ferramentas prontas,
pois buscou implementar internamente os principais componentes necessários para o processamento, análise, interpretação
e disponibilização dos resultados em tempo real.

Ao longo do desenvolvimento, foi construída uma pipeline própria de vídeo em C#, capaz de receber diferentes fontes,
como câmeras RTSP, arquivos de vídeo e dispositivos locais, decodificar frames com apoio do FFmpeg, executar estágios de
inferência, realizar tracking dos veículos, reconhecer placas, comparar os resultados com uma base cadastrada e gerar
eventos persistidos e exibidos em uma interface web.

Um dos principais diferenciais do projeto foi a integração direta com modelos de inteligência artificial em formato
ONNX. A solução utilizou modelos YOLOv8 para detecção de veículos e placas, além de uma implementação manual do fluxo de
OCR baseado no PaddleOCR, contemplando as redes necessárias para detecção de texto, orientação e reconhecimento de
caracteres. Essa abordagem permitiu demonstrar controle sobre o ciclo completo de inferência, incluindo
pré-processamento das imagens, execução dos modelos, pós-processamento das saídas e transformação dos resultados em
informações úteis para a aplicação.

Outro ponto relevante foi a implementação do tracking de objetos, essencial para manter a identidade de um mesmo veículo
ao longo dos frames. A partir do tracking, foi possível consolidar leituras de placa, reduzir ruídos do OCR, associar
corretamente placas aos veículos detectados e gerar eventos mais confiáveis quando o track é finalizado. Essa decisão
contribuiu para tornar o sistema mais robusto e mais próximo de um cenário real de monitoramento.

A arquitetura do sistema também buscou seguir boas práticas de organização e separação de responsabilidades. A divisão
em camadas, o uso de domínio, aplicação, infraestrutura, API, biblioteca técnica de vídeo e interface web permitiu
estruturar o projeto de forma modular, facilitando manutenção, testes e futuras evoluções. A utilização de banco de
dados, autenticação, autorização, eventos em tempo real via Server-Sent Events e retransmissão de vídeo processado por
RTSP complementou a solução, tornando-a mais próxima de uma plataforma operacional completa.

Como resultado, o projeto conseguiu integrar diferentes áreas de conhecimento, incluindo visão computacional,
inteligência artificial, processamento de vídeo, arquitetura de software, desenvolvimento backend, persistência de
dados, comunicação em tempo real e desenvolvimento frontend. Essa integração evidenciou a complexidade da solução e
demonstrou a aplicação prática dos conceitos estudados durante a pós-graduação.

Apesar das limitações naturais de um projeto acadêmico, especialmente relacionadas à precisão dos modelos, qualidade das
imagens, variações de iluminação, resolução das placas e capacidade de processamento em múltiplas câmeras, a solução
construída apresenta uma base sólida para evolução. Entre as melhorias futuras possíveis estão o treinamento de modelos
específicos para o domínio local, a exportação de métricas operacionais, a criação de dashboards mais completos, o
suporte a regras de negócio mais avançadas, a definição de regiões de interesse e a ampliação dos mecanismos de alerta.

Dessa forma, conclui-se que o projeto atingiu seu objetivo principal ao demonstrar uma solução funcional, integrada e
tecnicamente consistente para identificação de veículos por meio de análise de vídeo. Mais do que validar um caso de uso
específico, o trabalho mostrou a viabilidade de construir uma plataforma própria de Video Analytics, com potencial de
adaptação para diferentes contextos de segurança, monitoramento, controle de acesso e automação operacional.

---

Pontifícia Universidade Católica do Rio de Janeiro

Curso de Pós Graduação *Computer Vision Master*