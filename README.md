# 🧰 Meu Arsenal de Repositórios

Este repositório serve como um índice pessoal de ferramentas, bibliotecas e listas de recursos úteis do GitHub. O objetivo é ter um ponto de referência rápido e organizado para consultar no futuro, conforme a necessidade de novos projetos ou estudos surgir.

---

## ⚖️ Guia Rápido de Licenças (Para Projetos Pessoais vs. Comerciais / Micro-SaaS)

Antes de integrar um repositório no seu código, verifique o tipo de licença:

*   🟢 **MIT / Apache 2.0 / BSD / CC-BY:** Totalmente permissivas. Pode usar, modificar, integrar em código fechado e vender (*SaaS*, aplicações, APIs) sem ter de partilhar o seu próprio código. A Apache 2.0 exige apenas que preserve os avisos de direitos de autor originais.
*   🟡 **MPL 2.0 (Mozilla):** Meio-termo. Pode ser usada comercialmente em código fechado, mas se modificar diretamente o *código-fonte original da ferramenta*, essas modificações específicas têm de ser partilhadas.
*   🟠 **GPL v3:** *Copyleft*. Se criar uma aplicação que inclua ou derive deste código e a **distribuir** (ex: software desktop, executáveis locais), o seu software também terá de ser GPL (código aberto). Num modelo SaaS (onde o código corre apenas no seu servidor), as regras são ligeiramente mais brandas, mas requerem atenção.
*   🔴 **AGPL v3:** *Copyleft* forte para a Web. Excelente para uso pessoal ou interno (como no seu laboratório doméstico), mas **muito perigosa para Micro-SaaS ou APIs comerciais fechadas**. Se oferecer o software como um serviço web, é obrigado a abrir o código-fonte de toda a sua aplicação ao público.
*   🟣 **Fair-code / BSL / FSL:** Licenças *source-available* com restrições de uso definidas por cada projeto, como limites a serviços concorrentes. Leia os termos aplicáveis; não presuma as mesmas permissões de MIT ou Apache.

---

## 🧠 Inteligência Artificial, LLMs e Agentes

Ferramentas para rodar, construir e integrar modelos de inteligência artificial.

*   **[upstash/context7](https://github.com/upstash/context7)**
    *   **O que é:** Servidor MCP que fornece documentação atualizada de bibliotecas a agentes de código.
    *   **Quando usar:** Consultar APIs e exemplos durante a programação.
    *   **Licença:** 🟢 **MIT**.
*   **[ComposioHQ/composio](https://github.com/ComposioHQ/composio)**
    *   **O que é:** Plataforma de integrações e ferramentas para agentes de IA.
    *   **Quando usar:** Conectar agentes a serviços externos com autenticação e ações.
    *   **Licença:** 🟢 **MIT**.
*   **[stripe/ai](https://github.com/stripe/ai)**
    *   **O que é:** Ferramentas da Stripe para integrar pagamentos e APIs a agentes de IA.
    *   **Quando usar:** Desenvolver agentes que interagem com serviços da Stripe.
    *   **Licença:** 🟢 **MIT**.
*   **[elevenlabs/elevenlabs-mcp](https://github.com/elevenlabs/elevenlabs-mcp)**
    *   **O que é:** Servidor MCP da ElevenLabs para recursos de voz. O projeto está arquivado.
    *   **Quando usar:** Consultar a integração de voz existente e avaliar alternativas mantidas.
    *   **Licença:** 🟢 **MIT**.
*   **[magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)**
    *   **O que é:** Motor de inferência de código aberto que distribui modelos entre GPU, RAM e SSD.
    *   **Quando usar:** Avaliar a execução local de modelos em máquinas com recursos variados.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[ollama/ollama](https://github.com/ollama/ollama)**
    *   **O que é:** Uma ferramenta para rodar modelos de linguagem grandes (LLMs) diretamente na máquina local.
    *   **Quando usar:** Quando quiser interagir ou desenvolver com IA de forma gratuita, offline e com total privacidade.
    *   **Licença:** 🟢 **MIT** (Livre para uso comercial e pessoal).
*   **[langflow-ai/langflow](https://github.com/langflow-ai/langflow)**
    *   **O que é:** Uma interface visual (drag-and-drop) para construir aplicações de IA usando LangChain.
    *   **Quando usar:** Para prototipar rapidamente fluxos de trabalho complexos de IA sem precisar escrever tanto código.
    *   **Licença:** 🟢 **MIT** (Livre para uso comercial e pessoal).
*   **[OpenHands/OpenHands](https://github.com/OpenHands/OpenHands)**
    *   **O que é:** Um agente autônomo de engenharia de software open-source (antigo OpenDevin).
    *   **Quando usar:** Quando quiser uma IA que consiga executar comandos no terminal, navegar na web e desenvolver funcionalidades junto com você.
    *   **Licença:** 🟢 **MIT** (Livre para uso comercial e pessoal).
*   **[Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)**
    *   **O que é:** Uma lista curada com tutoriais e exemplos de aplicações construídas com LLMs.
    *   **Quando usar:** Quando precisar de inspiração arquitetônica ou exemplos práticos para criar seus aplicativos.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)**
    *   **O que é:** Um repositório focado em servidores MCP (Model Context Protocol).
    *   **Quando usar:** Para conectar seus assistentes de IA a fontes de dados locais de forma padronizada.
    *   **Licença:** 🟢 **CC0 / MIT** (Domínio público / Lista aberta).
*   **[JCodesMore/ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template)**
    *   **O que é:** Um template e agente que clona qualquer site com um único comando em Next.js.
    *   **Quando usar:** Para recuperar código-fonte ou estudar layouts complexos.
    *   **Licença:** 🟢 **MIT** (Livre para uso comercial).
*   **[hugohe3/ppt-master](https://github.com/hugohe3/ppt-master)**
    *   **O que é:** Ferramenta com IA que gera apresentações editáveis de PowerPoint.
    *   **Quando usar:** Para transformar textos em decks de slides profissionais rapidamente.
    *   **Licença:** 🟢 **MIT** (Livre para integração comercial).
*   **[trycompai/crm](https://github.com/trycompai/crm)**
    *   **O que é:** Um CRM open-source desenhado para ser operado por agentes de IA.
    *   **Quando usar:** Para estruturar bases de clientes geridas por agentes autônomos.
    *   **Licença:** 🟢 **MIT**.
*   **[PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)**
    *   **O que é:** Conjunto de ferramentas OCR multilíngue de alta precisão.
    *   **Quando usar:** Quando precisar extrair textos de PDFs ou fotos de forma automatizada.
    *   **Licença:** 🟢 **Apache 2.0** (Seguro para uso comercial e integração em APIs).
*   **[m-bain/whisperX](https://github.com/m-bain/whisperX)**
    *   **O que é:** Ferramenta ultra rápida de reconhecimento de fala com timestamps precisos.
    *   **Quando usar:** Para transcrever reuniões ou criar legendas perfeitas.
    *   **Licença:** 🟢 **BSD-2-Clause** (Totalmente permissiva).
*   **[danielmiessler/Fabric](https://github.com/danielmiessler/Fabric)**
    *   **O que é:** Framework open-source modular de prompts refinados por crowdsourcing.
    *   **Quando usar:** Para automatizar análises sem precisar "inventar" bons prompts.
    *   **Licença:** 🟢 **MIT** (Livre para uso comercial e pessoal).
*   **[simular-ai/Agent-S](https://github.com/simular-ai/Agent-S)**
    *   **O que é:** Framework aberto de IA que usa visão computacional para mover o mouse e interagir com o SO.
    *   **Quando usar:** Para automatizar ações no desktop em sistemas legados sem APIs.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[usestrix/strix](https://github.com/usestrix/strix)**
    *   **O que é:** Ferramenta open-source de *penetration testing* movida a IA.
    *   **Quando usar:** Para rodar varreduras de segurança em APIs ou pipelines.
    *   **Licença:** 🟢 **Apache 2.0** (Livre para uso interno e comercial).
*   **[MxCorpIn/Repolyze](https://github.com/MxCorpIn/Repolyze)**
    *   **O que é:** Analisador de repositórios GitHub para auditoria de código e arquitetura.
    *   **Quando usar:** Ao investigar código legado ou fazer auditorias de segurança.
    *   **Licença:** 🟢 **MIT** (Livre para uso comercial).
*   **[thruwire/foreman](https://github.com/thruwire/foreman)**
    *   **O que é:** Supervisor para agentes de código que monitora git diffs em tempo real.
    *   **Quando usar:** Para evitar loops infinitos em agentes de codificação.
    *   **Licença:** 🟢 **MIT** (Livre para integração).
*   **[hydra-db/open-glean](https://github.com/hydra-db/open-glean)**
    *   **O que é:** Workspace de busca com IA (alternativa ao Glean) para arquivos locais.
    *   **Quando usar:** Para perguntar sobre seus próprios documentos mantendo a privacidade.
    *   **Licença:** 🟢 **Apache 2.0** (Seguro para uso e hospedagem comercial).
*   **[opendatalab/MinerU](https://github.com/opendatalab/MinerU)**
    *   **O que é:** Extração de dados pesada que converte PDFs complexos em Markdown/JSON.
    *   **Quando usar:** Para preparar documentos complexos para RAG e LLMs.
    *   **Licença:** 🟣 **Apache 2.0 com termos adicionais** (atribuição obrigatória e licença comercial acima de 100 milhões de utilizadores ativos mensais ou US$ 20 milhões de receita mensal; consulte o LICENSE).
*   **[debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio)**
    *   **O que é:** Plataforma local de processamento de áudio (dublagem, transcrição, TTS).
    *   **Quando usar:** Como alternativa gratuita a APIs pagas de áudio na nuvem.
    *   **Licença:** 🔴 **AGPL v3**.
*   **[hexgrad/kokoro](https://github.com/hexgrad/kokoro)**
    *   **O que é:** Biblioteca de inferência para o modelo aberto de texto para fala Kokoro, com 82 milhões de parâmetros.
    *   **Quando usar:** Para gerar narração a partir de texto em projetos que executam um modelo TTS localmente.
    *   **Licença:** 🟢 **Apache 2.0** para o código e os pesos, segundo o repositório.
*   **[vectorize-io/hindsight](https://github.com/vectorize-io/hindsight)**
    *   **O que é:** Sistema de memória de longo prazo para agentes de IA.
    *   **Quando usar:** Para dar aos agentes a capacidade de consolidar aprendizados e fatos.
    *   **Licença:** 🟢 **MIT**.
*   **[obra/superpowers](https://github.com/obra/superpowers)**
    *   **O que é:** Framework e metodologia TDD para agentes de IA.
    *   **Quando usar:** Para forçar o agente a planear e testar código estruturado.
    *   **Licença:** 🟢 **MIT** (Livre para uso e modificação).
*   **[Juliusolsson05/openSEO](https://github.com/Juliusolsson05/openSEO)**
    *   **O que é:** Motor de conteúdo IA focado em SEO para blogs e landing pages.
    *   **Quando usar:** Para gerar conteúdo otimizado sem aspecto de "IA genérica".
    *   **Licença:** 🔴 **GPL v3**.
*   **[ChrisCompton/omniroute](https://github.com/ChrisCompton/omniroute)**
    *   **O que é:** Gateway de IA para acesso a dezenas de provedores de LLMs.
    *   **Quando usar:** Para roteamento e fallback visando redução de custos de API.
    *   **Licença:** 🟢 **MIT** (Livre para integração em arquiteturas fechadas).
*   **[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)**
    *   **O que é:** Biblioteca para agentes gerarem vídeos via HTML programático.
    *   **Quando usar:** Para renderizar animações de alta qualidade de forma padronizada.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill)**
    *   **O que é:** Ferramenta que converte livros técnicos e PDFs em "skills" para a IA.
    *   **Quando usar:** Para permitir que uma IA consulte regras e modelos mentais de autores específicos.
    *   **Licença:** 🟢 **MIT** (Pode usar para criar skills privadas).
*   **[KittyCAD/text-to-cad-ui](https://github.com/KittyCAD/text-to-cad-ui)**
    *   **O que é:** Interface leve para interagir com a API Zoo Text-to-CAD; o projeto foi descontinuado e incorporado ao Design Studio.
    *   **Quando usar:** Para consultar a antiga interface de prototipagem CAD baseada em prompts de texto.
    *   **Licença:** 🟢 **MIT**.
    *   **Status:** Arquivado no GitHub; funcionalidade migrada para o Design Studio.
*   **[TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents)**
    *   **O que é:** Equipa de múltiplos agentes focada em análise de ações.
    *   **Quando usar:** Apenas para estudos sobre o comportamento de agentes no debate financeiro.
    *   **Licença:** 🟢 **Apache 2.0** (Permissiva para uso e estudo).
*   **[bilawalsidhu/gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view)**
    *   **O que é:** Uma consola de inteligência em tempo real para o planeta Terra, que exibe um globo 3D interativo.
    *   **Quando usar:** Para explorar, seguir e inspecionar sinais globais (como navios, aviões, satélites, terramotos e clima) de forma visual e com suporte a comandos de voz.
    *   **Licença:** 🟢 **MIT** para o código; dados e recursos de terceiros têm termos próprios, incluindo alguns com restrições para uso comercial.
*   **[HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)**
    *   **O que é:** Um agente de *trading* pessoal alimentado por IA, composto por equipas de agentes múltiplos dedicados a investigar, testar (*backtesting*) e gerar relatórios.
    *   **Quando usar:** Quando quiser transformar ideias e estratégias em código para testar contra o mercado e analisar o comportamento e estrutura do mesmo.
    *   **Licença:** 🟢 **MIT** (Geralmente livre para construir as suas próprias lógicas).
*   **[THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC)**
    *   **O que é:** Uma ferramenta que converte instantaneamente qualquer tópico, documento, link web ou vídeo do YouTube numa sala de aula interativa gerida por IA.
    *   **Quando usar:** Para gerar um curso dinâmico, gerar questionários interativos (*quizzes*) e recorrer a professores IA baseados em múltiplos agentes para explorar conceitos de forma adaptativa.
    *   **Licença:** 🟢 **MIT / Apache 2.0** (Seguro para utilização).
*   **[ifixai-ai/iFixAi](https://github.com/ifixai-ai/iFixAi)**
    *   **O que é:** Uma ferramenta dedicada à auditoria independente de agentes de IA, desenhada para testar exaustivamente as respostas e as permissões destas automações.
    *   **Quando usar:** Para detetar preventivamente fugas de dados, falhas em regras ou ações não autorizadas antes de os clientes confiarem as suas operações ao agente, permitindo até a atribuição de uma classificação de desempenho (de A a F).
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology)**
    *   **O que é:** Framework Python para criar camadas semânticas e grafos de conhecimento sobre dados, ajudando agentes e LLMs a recuperar contexto e gerar consultas de forma mais determinística.
    *   **Quando usar:** Para estruturar dados e melhorar a recuperação de contexto e a explicabilidade em fluxos de trabalho com IA.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[alibaba/open-code-review](https://github.com/alibaba/open-code-review)**
    *   **O que é:** Ferramenta híbrida de revisão de código que combina verificações determinísticas e agentes LLM, com comentários por linha e regras para várias linguagens.
    *   **Quando usar:** Para automatizar revisões de código e identificar problemas como falhas de segurança, concorrência e qualidade em pull requests.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[botpress/botpress](https://github.com/botpress/botpress)**
    *   **O que é:** Plataforma para criar e implantar chatbots e agentes de IA.
    *   **Quando usar:** Para desenvolver assistentes conversacionais integrados a aplicações e serviços.
    *   **Licença:** 🟢 **MIT**
*   **[vivekn/sentiment](https://github.com/vivekn/sentiment)**
    *   **O que é:** Ferramenta de análise de sentimento com técnicas de aprendizado de máquina.
    *   **Quando usar:** Para experimentar classificação de sentimento em textos.
    *   **Licença:** 🟢 **BSD 2-Clause**.
*   **[NicolasHug/Surprise](https://github.com/NicolasHug/Surprise)**
    *   **O que é:** Biblioteca Python para criar e avaliar sistemas de recomendação.
    *   **Quando usar:** Para testar algoritmos que recomendam itens a partir de avaliações de usuários.
    *   **Licença:** 🟢 **BSD-3-Clause**
*   **[tensorflow/tfjs-examples](https://github.com/tensorflow/tfjs-examples)**
    *   **O que é:** Coleção de exemplos construídos com TensorFlow.js, incluindo tarefas de reconhecimento de imagens.
    *   **Quando usar:** Para estudar ou iniciar projetos de aprendizado de máquina executados em JavaScript.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)**
    *   **O que é:** Agente de IA extensível da Nous Research, com ferramentas, memória e suporte a diferentes modelos.
    *   **Quando usar:** Para explorar um agente pessoal que executa tarefas e pode adaptar habilidades ao uso.
    *   **Licença:** 🟢 **MIT**
*   **[mvschwarz/openrig](https://github.com/mvschwarz/openrig)**
    *   **O que é:** Sistema para definir e executar equipes persistentes de agentes de programação, configuradas em YAML.
    *   **Quando usar:** Para coordenar diferentes agentes e harnesses de programação como uma equipe organizada.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[lllyasviel/Fooocus](https://github.com/lllyasviel/Fooocus)**
    *   **O que é:** Interface para gerar imagens com modelos Stable Diffusion, com foco em simplificar a configuração e os controles.
    *   **Quando usar:** Para criar imagens a partir de prompts sem montar manualmente um fluxo complexo de geração.
    *   **Licença:** 🔴 **GPL v3**
*   **[openai/whisper](https://github.com/openai/whisper)**
    *   **O que é:** Modelo e código para reconhecimento automático de fala e transcrição multilíngue.
    *   **Quando usar:** Para transcrever áudio ou integrar reconhecimento de fala em aplicações.
    *   **Licença:** 🟢 **MIT**
*   **[anomalyco/opencode](https://github.com/anomalyco/opencode)**
    *   **O que é:** Agente de programação open-source que pode ser usado pelo terminal ou interface gráfica.
    *   **Quando usar:** Para trabalhar em código com assistência de modelos de IA.
    *   **Licença:** 🟢 **MIT**
*   **[andrewyng/openworker](https://github.com/andrewyng/openworker)**
    *   **O que é:** Aplicação desktop para um agente de IA pesquisar, escrever, revisar código e operar ferramentas.
    *   **Quando usar:** Para delegar tarefas de computador a um agente com ferramentas configuradas.
    *   **Licença:** 🟢 **MIT**
*   **[trailhq/Trail-Code](https://github.com/trailhq/Trail-Code)**
    *   **O que é:** Camada de contexto para agentes de programação, com mapa do código e aprendizados compartilháveis pelo Git.
    *   **Quando usar:** Para ajudar agentes a recuperar decisões e contexto entre sessões de desenvolvimento.
    *   **Licença:** 🟢 **MIT**
*   **[paperclipai/paperclip](https://github.com/paperclipai/paperclip)**
    *   **O que é:** Plataforma self-hosted para coordenar equipes de agentes de IA, com tarefas, metas e orçamento.
    *   **Quando usar:** Para organizar vários agentes e acompanhar o trabalho deles em um painel.
    *   **Licença:** 🟢 **MIT**
*   **[666ghj/MiroFish](https://github.com/666ghj/MiroFish)**
    *   **O que é:** Motor de simulação de enxames de agentes para explorar cenários e previsões.
    *   **Quando usar:** Para experimentar simulações sociais com agentes e modelos de linguagem.
    *   **Licença:** 🔴 **AGPL v3**
*   **[pgalko/BambooAI](https://github.com/pgalko/BambooAI)**
    *   **O que é:** Ambiente de análise de dados com IA, voltado à transparência e à reprodução dos resultados.
    *   **Quando usar:** Para explorar conjuntos de dados por meio de análises Python revisáveis.
    *   **Licença:** 🟢 **MIT**
*   **[moonshine-ai/moonshine-v2](https://github.com/moonshine-ai/moonshine-v2)**
    *   **O que é:** Kit open-source de voz e reconhecimento de fala em tempo real, com execução local.
    *   **Quando usar:** Para criar interfaces de voz e transcrição com baixa latência.
    *   **Licença:** Consulte as licenças do código e dos modelos no repositório.
*   **[ucbepic/docetl](https://github.com/ucbepic/docetl)**
    *   **O que é:** Sistema de ETL de documentos com processamento orientado por LLMs.
    *   **Quando usar:** Para transformar e extrair dados de coleções de documentos.
    *   **Licença:** 🟢 **MIT**
*   **[assistant-ui/assistant-ui](https://github.com/assistant-ui/assistant-ui)**
    *   **O que é:** Biblioteca React/TypeScript de componentes para interfaces de chat com IA.
    *   **Quando usar:** Para criar experiências de conversa integradas a aplicações web.
    *   **Licença:** 🟢 **MIT**
*   **[Lightning-AI/LitServe](https://github.com/Lightning-AI/LitServe)**
    *   **O que é:** Framework Python para expor modelos de IA como serviços de inferência.
    *   **Quando usar:** Para criar APIs de inferência com controle sobre lógica, batching e escala.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)**
    *   **O que é:** Plugin de memória persistente que resume sessões de agentes e recupera contexto relevante.
    *   **Quando usar:** Para manter contexto entre sessões de Claude Code e outros agentes suportados.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[github/spec-kit](https://github.com/github/spec-kit)**
    *   **O que é:** Kit open-source para desenvolvimento orientado por especificações.
    *   **Quando usar:** Para estruturar requisitos e etapas de implementação antes de gerar ou alterar código.
    *   **Licença:** 🟢 **MIT**
*   **[Jakeschincariol/founder-skill](https://github.com/Jakeschincariol/founder-skill)**
    *   **O que é:** Coleção de skills Claude para avaliar ideias de negócio sob ângulos como estratégia, marketing e finanças.
    *   **Quando usar:** Para testar premissas de um negócio antes de investir no lançamento.
    *   **Licença:** 🟢 **MIT**
*   **[coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)**
    *   **O que é:** Coleção de skills de marketing para agentes, cobrindo CRO, redação, SEO técnico e on-page, SEO para mecanismos de busca com IA, analytics e crescimento.
    *   **Quando usar:** Para orientar agentes em tarefas de marketing, otimização de conversão e melhoria da descoberta e citação de conteúdo em buscadores tradicionais e de IA.
    *   **Licença:** 🟢 **MIT**
*   **[affaan-m/ECC](https://github.com/affaan-m/ECC)**
    *   **O que é:** Sistema de otimização de desempenho para *agent harnesses*, com ferramentas e práticas para fluxos de desenvolvimento assistidos por IA.
    *   **Quando usar:** Para ampliar e padronizar o ambiente de agentes de programação.
    *   **Licença:** 🟢 **MIT**
*   **[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)**
    *   **O que é:** Ferramenta para criar interfaces de linha de comando que agentes possam usar com aplicações existentes.
    *   **Quando usar:** Para automatizar programas que não oferecem uma API adequada ao agente.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[firecrawl/anydoc](https://github.com/firecrawl/anydoc)**
    *   **O que é:** Biblioteca Rust que converte documentos e planilhas em Markdown.
    *   **Quando usar:** Para preparar arquivos de formatos variados para busca, indexação ou RAG.
    *   **Licença:** 🟢 **MIT**.
*   **[google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)**
    *   **O que é:** Plugin para desenvolver especificações com contexto de projeto e revisões independentes por agentes.
    *   **Quando usar:** Para estruturar e revisar decisões de arquitetura antes de implementar mudanças.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[goodnight000/api-anything](https://github.com/goodnight000/api-anything)**
    *   **O que é:** Ferramenta que transforma chamadas de sites em operações de API que agentes podem reutilizar.
    *   **Quando usar:** Para integrar agentes com sites que não oferecem uma API pública adequada.
    *   **Licença:** 🟢 **MIT**.
*   **[magnitudedev/browser-agent](https://github.com/magnitudedev/browser-agent)**
    *   **O que é:** Agente de navegador open-source que usa visão computacional para navegar e interagir com páginas.
    *   **Quando usar:** Para automatizar tarefas web, testar interfaces ou operar fluxos sem API.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop)**
    *   **O que é:** CLI e biblioteca C para agentes observarem e operarem aplicativos desktop pela árvore de acessibilidade.
    *   **Quando usar:** Para automatizar interfaces nativas em Windows, macOS e Linux sem depender de reconhecimento por pixels.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[head-tea/openchatcut](https://github.com/head-tea/openchatcut)**
    *   **O que é:** Editor de vídeo local que permite editar por conversa com IA e renderizar com Remotion.
    *   **Quando usar:** Para cortar, legendar e montar vídeos descrevendo as alterações em linguagem natural.
    *   **Licença:** 🔴 **AGPL v3**
*   **[morluto/rea](https://github.com/morluto/rea)**
    *   **O que é:** Ferramenta de engenharia reversa com agentes, capaz de investigar o comportamento de aplicações e binários nativos.
    *   **Quando usar:** Para analisar aplicações quando o código-fonte ou a documentação não explicam seu funcionamento.
    *   **Licença:** 🟢 **MIT**
*   **[experientiallabs/experiential](https://github.com/experientiallabs/experiential)**
    *   **O que é:** Gateway open-source compatível com a API da OpenAI que encaminha workflows de agentes para modelos locais, próprios ou hospedados.
    *   **Quando usar:** Para centralizar o acesso a diferentes modelos e rotear tarefas de agentes.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[SciPhi-AI/R2R](https://github.com/SciPhi-AI/R2R)**
    *   **O que é:** Sistema de RAG com recursos agentivos, ingestão de dados e API REST para busca e recuperação de informação.
    *   **Quando usar:** Para construir aplicações que consultam documentos próprios com respostas apoiadas nas fontes.
    *   **Licença:** 🟢 **MIT**
*   **[zaidmukaddam/Scira](https://github.com/zaidmukaddam/Scira)**
    *   **O que é:** Mecanismo de busca com IA que pesquisa a web e apresenta respostas com citações.
    *   **Quando usar:** Para estudar ou hospedar uma experiência de busca na web com síntese por IA.
    *   **Licença:** 🔴 **AGPL v3**
*   **[Orkas-AI/Orkas](https://github.com/Orkas-AI/Orkas)**
    *   **O que é:** Aplicativo desktop local-first que coordena uma equipe de agentes de IA, incluindo agentes especialistas e ferramentas de programação externas.
    *   **Quando usar:** Para dividir objetivos em tarefas e acompanhar projetos e automações conduzidos por agentes.
    *   **Licença:** 🟢 **MIT**
*   **[outsourc-e/hermes-workspace](https://github.com/outsourc-e/hermes-workspace)**
    *   **O que é:** Workspace web para o Hermes Agent, com chat, arquivos, memória, skills, terminal e controle de fluxos com múltiplos agentes.
    *   **Quando usar:** Para reunir as ferramentas de uso e operação do Hermes em uma interface de workspace.
    *   **Licença:** 🟢 **MIT**
*   **[colbymchenry/codegraph](https://github.com/colbymchenry/codegraph)**
    *   **O que é:** Grafo local de conhecimento do código, sincronizado com alterações para fornecer contexto a agentes de programação.
    *   **Quando usar:** Para ajudar agentes a navegar por relações entre símbolos e arquivos, reduzindo buscas e contexto repetido.
    *   **Licença:** 🟢 **MIT**
*   **[junhoyeo/tokscale](https://github.com/junhoyeo/tokscale)**
    *   **O que é:** CLI e painel para acompanhar uso de tokens e custos em vários agentes de programação.
    *   **Quando usar:** Para analisar o consumo local por ferramenta e sessão; o envio de dados para o leaderboard é opcional.
    *   **Licença:** CLI e núcleo sob **MIT**; aplicação web sob **AGPL v3**; conteúdo curado em `packages/frontend/src/content` sob **CC BY 4.0**.
*   **[langgenius/dify](https://github.com/langgenius/dify)**
    *   **O que é:** Plataforma para criar aplicações com agentes, workflows, RAG e integração a modelos e ferramentas.
    *   **Quando usar:** Para prototipar e operar aplicações de IA com fluxos visuais, base de conhecimento e APIs.
    *   **Licença:** 🟣 **Dify Open Source License**, baseada em Apache 2.0 com condições adicionais para serviços multi-tenant e alterações de marca no frontend.
*   **[Anil-matcha/Open-Generative-AI](https://github.com/Anil-matcha/Open-Generative-AI)**
    *   **O que é:** Aplicação self-hosted para geração de imagens e vídeos com modelos de IA.
    *   **Quando usar:** Para experimentar fluxos de geração de mídia em uma instalação própria.
    *   **Licença:** 🟢 **MIT**.
*   **[yakhyo/uniface](https://github.com/yakhyo/uniface)**
    *   **O que é:** Biblioteca Python unificada para análise facial em aplicações de visão computacional.
    *   **Quando usar:** Para integrar tarefas de análise facial em projetos Python com autorização adequada.
    *   **Licença:** 🟢 **MIT**.
*   **[langchain-ai/langchain](https://github.com/langchain-ai/langchain)**
    *   **O que é:** Framework para desenvolver aplicações com modelos de linguagem, ferramentas, dados e agentes.
    *   **Quando usar:** Para montar fluxos de aplicação que conectam LLMs a fontes de dados e ferramentas.
    *   **Licença:** 🟢 **MIT**.
*   **[openclaw/openclaw](https://github.com/openclaw/openclaw)**
    *   **O que é:** Assistente de IA pessoal e open-source que pode operar em diferentes sistemas e plataformas de mensagens.
    *   **Quando usar:** Para executar um assistente próprio que recebe tarefas e interage com serviços conectados.
    *   **Licença:** 🟢 **MIT**.
*   **[mem0ai/mem0](https://github.com/mem0ai/mem0)**
    *   **O que é:** Camada de memória persistente para aplicações e agentes de IA.
    *   **Quando usar:** Para guardar e recuperar contexto de usuários e tarefas entre interações com um agente.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[ruvnet/ruflo](https://github.com/ruvnet/ruflo)**
    *   **O que é:** Plataforma para orquestrar agentes de IA, workflows e equipes de agentes, com recursos de memória e RAG.
    *   **Quando usar:** Para coordenar fluxos multiagente e integrar agentes a ferramentas de desenvolvimento.
    *   **Licença:** 🟢 **MIT**.
*   **[crewAIInc/crewAI](https://github.com/crewAIInc/crewAI)**
    *   **O que é:** Framework para definir agentes de IA com papéis e tarefas que colaboram em um fluxo.
    *   **Quando usar:** Para dividir um processo em etapas executadas por agentes especializados.
    *   **Licença:** 🟢 **MIT**.
*   **[FoundationAgents/MetaGPT](https://github.com/FoundationAgents/MetaGPT)**
    *   **O que é:** Framework multiagente que organiza agentes em papéis inspirados em uma equipe de desenvolvimento de software.
    *   **Quando usar:** Para experimentar a divisão de requisitos e tarefas de programação entre agentes.
    *   **Licença:** 🟢 **MIT**.
*   **[microsoft/autogen](https://github.com/microsoft/autogen)**
    *   **O que é:** Framework da Microsoft para criar aplicações de IA com agentes que conversam e colaboram.
    *   **Quando usar:** Para consultar ou manter aplicações baseadas no ecossistema AutoGen.
    *   **Licença:** 🟢 **CC BY 4.0**.
    *   **Status:** Arquivado no GitHub.
*   **[Aider-AI/aider](https://github.com/Aider-AI/aider)**
    *   **O que é:** Assistente de programação com IA que trabalha com repositórios Git pelo terminal.
    *   **Quando usar:** Para editar código em uma sessão colaborativa com um modelo de linguagem e revisar as alterações no Git.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[huggingface/transformers](https://github.com/huggingface/transformers)**
    *   **O que é:** Biblioteca com implementações de modelos de aprendizado de máquina para texto, visão, áudio e tarefas multimodais.
    *   **Quando usar:** Para carregar, treinar ou executar modelos publicados no ecossistema Hugging Face.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[vllm-project/vllm](https://github.com/vllm-project/vllm)**
    *   **O que é:** Engine de inferência e serving de modelos de linguagem com foco em alto throughput e eficiência de memória.
    *   **Quando usar:** Para servir modelos de linguagem em aplicações ou infraestrutura própria.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)**
    *   **O que é:** Implementação em C/C++ para inferência de modelos de linguagem em diferentes hardwares.
    *   **Quando usar:** Para executar modelos localmente, inclusive em máquinas sem GPU dedicada.
    *   **Licença:** 🟢 **MIT**.
*   **[run-llama/llama_index](https://github.com/run-llama/llama_index)**
    *   **O que é:** Framework para conectar aplicações de IA a documentos, bancos de dados e outras fontes de dados.
    *   **Quando usar:** Para preparar dados e construir aplicações de busca, RAG e agentes com contexto externo.
    *   **Licença:** 🟢 **MIT**.
*   **[karpathy/nanochat](https://github.com/karpathy/nanochat)**
    *   **O que é:** Implementação compacta e educacional de um chatbot treinado com um pipeline de modelo de linguagem.
    *   **Quando usar:** Para estudar as etapas de treinamento e execução de um modelo de linguagem de ponta a ponta.
    *   **Licença:** 🟢 **MIT**.
*   **[infiniflow/ragflow](https://github.com/infiniflow/ragflow)**
    *   **O que é:** Engine open-source de RAG para processar documentos e recuperar contexto para aplicações de IA.
    *   **Quando usar:** Para criar busca e respostas apoiadas em coleções próprias de documentos.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[zilliztech/claude-context](https://github.com/zilliztech/claude-context)**
    *   **O que é:** Servidor MCP de busca de código que indexa uma base de código para uso por agentes de programação.
    *   **Quando usar:** Para ajudar um agente compatível com MCP a localizar trechos e relações em projetos extensos.
    *   **Licença:** 🟢 **MIT**.
*   **[supermemoryai/supermemory](https://github.com/supermemoryai/supermemory)**
    *   **O que é:** Plataforma de memória e contexto para aplicações e agentes de IA, com opção de execução local.
    *   **Quando usar:** Para armazenar e recuperar informações que precisam persistir entre tarefas de IA.
    *   **Licença:** 🟢 **MIT**.
*   **[Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI)**
    *   **O que é:** Interface gráfica modular baseada em nós para criar workflows de geração de mídia com modelos de difusão.
    *   **Quando usar:** Para montar, executar e compartilhar pipelines de geração de imagens e outras mídias.
    *   **Licença:** 🟠 **GPL v3**.
*   **[lobehub/lobehub](https://github.com/lobehub/lobehub)**
    *   **O que é:** Plataforma de chat e agentes de IA da LobeHub, anteriormente chamada LobeChat.
    *   **Quando usar:** Para explorar uma interface de equipe com agentes que executam tarefas em conversas e serviços conectados.
    *   **Licença:** 🟣 **LobeHub Community License**, baseada em Apache 2.0 com condições adicionais para distribuir obras derivadas.
*   **[e2b-dev/awesome-ai-agents](https://github.com/e2b-dev/awesome-ai-agents)**
    *   **O que é:** Lista curada de agentes autônomos de IA e projetos relacionados.
    *   **Quando usar:** Para descobrir projetos de agentes, comparar abordagens e encontrar referências.
    *   **Licença:** **CC BY-NC-SA 4.0**; uso não comercial e compartilhamento de adaptações sob a mesma licença.
*   **[stablyai/orca](https://github.com/stablyai/orca)**
    *   **O que é:** Aplicativo para coordenar bots e agentes de programação em workspaces paralelos, usando suas próprias assinaturas de ferramentas como Claude Code e Codex.
    *   **Quando usar:** Para delegar tarefas de desenvolvimento a agentes em paralelo e revisar o trabalho pelo desktop, celular ou execução remota.
    *   **Licença:** 🟢 **MIT**.
*   **[InteraOne/InteraOne](https://github.com/InteraOne/InteraOne)**
    *   **O que é:** Alternativa open-source e self-hosted a plataformas de atendimento como Intercom e Zendesk, com agentes de IA.
    *   **Quando usar:** Para testar fluxos de suporte ao cliente com IA em uma instalação própria.
    *   **Licença:** **Apache 2.0** na Community Edition; componentes em `/ee` seguem uma licença Enterprise separada.

---

## 🧩 Skills e Comportamentos para Agentes de IA

Repositórios com skills e extensões de instruções para agentes (Cursor, Claude, Codex, etc.). Alguns incluem ferramentas e código além de ficheiros de texto; confira a licença e os requisitos de cada projeto antes de usar.

*   **[Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)**
    *   **O que é:** Skills de direção visual para agentes de programação, com referências e verificação no navegador.
    *   **Quando usar:** Orientar a criação de interfaces com maior cuidado visual.
    *   **Licença:** 🟢 **MIT**.
*   **[tt-a1i/archify](https://github.com/tt-a1i/archify)**
    *   **O que é:** Ferramenta para explorar a arquitetura de bases de código com diagramas.
    *   **Quando usar:** Entender a estrutura de um projeto antes de modificá-lo.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[KnowifyLab/Understand-Anything](https://github.com/KnowifyLab/Understand-Anything)**
    *   **O que é:** Skill que transforma código em um grafo de conhecimento interativo.
    *   **Quando usar:** Explorar relações entre componentes e fazer perguntas sobre o projeto.
    *   **Licença:** 🟢 **MIT**.
*   **[AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo)**
    *   **O que é:** Conjunto de skills para auditoria e planejamento de SEO.
    *   **Quando usar:** Revisar a presença orgânica de um site com um agente.
    *   **Licença:** 🟢 **MIT**.
*   **[AgriciDaniel/claude-blog](https://github.com/AgriciDaniel/claude-blog)**
    *   **O que é:** Skills para planejar e produzir conteúdo de blog com Claude.
    *   **Quando usar:** Organizar a criação e revisão de artigos.
    *   **Licença:** 🟢 **MIT**.
*   **[zubair-trabzada/geo-seo-claude](https://github.com/zubair-trabzada/geo-seo-claude)**
    *   **O que é:** Skill voltada a SEO e visibilidade em respostas de mecanismos generativos.
    *   **Quando usar:** Avaliar conteúdo para buscas tradicionais e respostas de IA.
    *   **Licença:** 🟢 **MIT**.
*   **[Ryze-AI-Adgent/open-seo-mcp-claude-skills](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills)**
    *   **O que é:** Skills de SEO para uso com o servidor MCP da Ryze AI.
    *   **Quando usar:** Executar análises de SEO com os dados disponíveis na integração.
    *   **Licença:** 🟢 **MIT**.
*   **[zubair-trabzada/ai-marketing-claude](https://github.com/zubair-trabzada/ai-marketing-claude)**
    *   **O que é:** Skills de marketing para agentes Claude.
    *   **Quando usar:** Apoiar planejamento e produção de campanhas.
    *   **Licença:** 🟢 **MIT**.
*   **[ericosiu/ai-marketing-skills](https://github.com/ericosiu/ai-marketing-skills)**
    *   **O que é:** Coleção de skills para tarefas de marketing com agentes.
    *   **Quando usar:** Reutilizar orientações de marketing em diferentes projetos.
    *   **Licença:** 🟢 **MIT**.
*   **[charlie947/social-media-skills](https://github.com/charlie947/social-media-skills)**
    *   **O que é:** Coleção de skills para produção e gestão de conteúdo em redes sociais.
    *   **Quando usar:** Padronizar tarefas de conteúdo social com agentes.
    *   **Licença:** 🟢 **MIT**.
*   **[vyralcontent/content-skills](https://github.com/vyralcontent/content-skills)**
    *   **O que é:** Skills para criação de conteúdo de vídeo curto.
    *   **Quando usar:** Planejar e produzir peças para redes sociais.
    *   **Licença:** 🟢 **MIT**.
*   **[czlonkowski/n8n-skills](https://github.com/czlonkowski/n8n-skills)**
    *   **O que é:** Skills para orientar agentes na criação de workflows n8n.
    *   **Quando usar:** Desenvolver e revisar automações no n8n.
    *   **Licença:** 🟢 **MIT**.
*   **[anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins)**
    *   **O que é:** Plugins da Anthropic para tarefas de trabalho com conhecimento.
    *   **Quando usar:** Explorar fluxos reutilizáveis de trabalho em diferentes áreas.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[viclaranja/hormozi-ai-skill](https://github.com/viclaranja/hormozi-ai-skill)**
    *   **O que é:** Skill de análise de ofertas e marketing inspirada em materiais de Alex Hormozi.
    *   **Quando usar:** Revisar propostas comerciais e posicionamento. Materiais de terceiros têm direitos próprios.
    *   **Licença:** 🟢 **MIT (código do repositório)**.
*   **[wondelai/skills](https://github.com/wondelai/skills)**
    *   **O que é:** Coleção de skills de negócios, marketing, design e programação.
    *   **Quando usar:** Reutilizar instruções especializadas em agentes.
    *   **Licença:** 🟢 **MIT**.
*   **[RinDig/icm-architect](https://github.com/RinDig/icm-architect)**
    *   **O que é:** Skill para estruturar espaços de trabalho e contexto de agentes.
    *   **Quando usar:** Planejar uma organização de arquivos e instruções para agentes.
    *   **Licença:** 🟢 **MIT**.
*   **[vercel-labs/skills (find-skills)](https://github.com/vercel-labs/skills)**
    *   **O que é:** "Meta-skill" para o agente descobrir outras skills autonomamente.
    *   **Quando usar:** Para ajudar o agente a encontrar e carregar uma skill adequada à tarefa.
    *   **Licença:** 🟢 **MIT**
*   **[mattpocock/skills (grill-me / improve-codebase / tdd / handoff / triage / prototype)](https://github.com/mattpocock/skills)**
    *   **O que é:** Coleção gigante de regras rígidas de arquitetura, testes e *debugging*.
    *   **Quando usar:** Para aplicar fluxos reutilizáveis de planejamento, testes, revisão e prototipagem com agentes.
    *   **Licença:** 🟢 **MIT**
*   **[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)**
    *   **O que é:** Skills e utilitários que reduzem o texto das respostas e a saída de ferramentas de agentes de programação, preservando o conteúdo técnico.
    *   **Quando usar:** Para diminuir a verbosidade e o volume de tokens no uso do Codex e de outros agentes.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser)**
    *   **O que é:** Equipa o agente com um navegador real.
    *   **Quando usar:** Para automatizar navegação, cliques, preenchimento de formulários e leitura de páginas por um agente.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[anthropics/skills (frontend-design / canvas-design)](https://github.com/anthropics/skills)**
    *   **O que é:** Skills para orientar a criação de interfaces e de arte visual em arquivos PNG ou PDF.
    *   **Quando usar:** Para orientar agentes na implementação de interfaces ou na criação de peças visuais estáticas.
    *   **Licença:** 🟢 **Apache 2.0** nas licenças das skills consultadas.
*   **[cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)**
    *   **O que é:** Auditoria de segurança *step-by-step* liderada pela Cloudflare.
    *   **Quando usar:** Para conduzir uma revisão estruturada de segurança em uma aplicação.
    *   **Licença:** 🟢 **MIT**.
*   **[Nutlope/hallmark](https://github.com/Nutlope/hallmark)**
    *   **O que é:** Skill para remover traços estéticos que denunciam que um site foi feito por IA.
    *   **Quando usar:** Para revisar interfaces e reduzir padrões visuais genéricos associados a sites gerados por IA.
    *   **Licença:** 🟢 **MIT**
*   **[uizze/uizze (anti-ui-slop)](https://github.com/uizze/uizze)**
    *   **O que é:** Skills de design para agentes, incluindo uma que ajuda a evitar interfaces genéricas e padrões visuais comuns em telas geradas por IA.
    *   **Quando usar:** Para orientar a criação e revisão de interfaces com base no produto e no sistema visual existente.
    *   **Licença:** 🟢 **MIT**
*   **[nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)**
    *   **O que é:** Fornece inteligência de design para gerar landing pages comerciais completas com as cores/tipografia corretas.
    *   **Quando usar:** Para orientar agentes na criação de landing pages com escolhas coerentes de cores e tipografia.
    *   **Licença:** 🟢 **MIT** (Totalmente permissivo para uso profissional).
*   **[DietrichGebert/ponytail](https://github.com/dietrichgebert/ponytail)**
    *   **O que é:** Skill e conjunto de plugins que orientam agentes de IA a resolver tarefas com o mínimo de código necessário, mantendo validações, segurança e testes.
    *   **Quando usar:** Para incentivar agentes de programação a reutilizar o que já existe, evitar complexidade desnecessária e revisar alterações ou repositórios.
    *   **Licença:** 🟢 **MIT**
*   **[GoogleChrome/modern-web-guidance](https://github.com/googlechrome/modern-web-guidance)**
    *   **O que é:** Conjunto de skills com boas práticas modernas da plataforma web e dados de compatibilidade de navegadores para agentes de programação.
    *   **Quando usar:** Para orientar agentes na criação ou modernização de aplicações web, com foco em APIs atuais, desempenho e acessibilidade.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[vercel-labs/agent-skills (web-design-guidelines)](https://github.com/vercel-labs/agent-skills)**
    *   **O que é:** Coleção oficial de skills da Vercel, incluindo uma para revisar código de interface segundo práticas de acessibilidade, desempenho e UX.
    *   **Quando usar:** Para inspecionar interfaces web e receber apontamentos ligados a regras atuais de implementação.
    *   **Licença:** 🟢 **MIT**
*   **[mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)**
    *   **O que é:** Skill de pesquisa que reúne informações recentes de fontes como Reddit, X, YouTube, Hacker News e web para sintetizar um resumo fundamentado.
    *   **Quando usar:** Para pesquisar um tema em várias fontes e obter uma síntese com contexto.
    *   **Licença:** 🟢 **MIT**
*   **[blader/humanizer](https://github.com/blader/humanizer)**
    *   **O que é:** Skill que revisa textos para reduzir padrões comuns de escrita gerada por IA.
    *   **Quando usar:** Para editar textos e deixá-los mais naturais e menos genéricos.
    *   **Licença:** 🟢 **MIT**
*   **[pbakaus/impeccable](https://github.com/pbakaus/impeccable)**
    *   **O que é:** Vocabulário e conjunto de comandos de design para orientar agentes de programação na criação e revisão de interfaces.
    *   **Quando usar:** Para aprimorar o acabamento visual de interfaces e identificar problemas de design.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)**
    *   **O que é:** Skill que transforma bases de código, documentação, esquemas SQL, configurações e PDFs em um grafo de conhecimento consultável.
    *   **Quando usar:** Para explorar relações e contexto em projetos extensos sem depender de um banco vetorial.
    *   **Licença:** 🟢 **Apache 2.0 / MIT**
*   **[shadcn/improve](https://github.com/shadcn/improve)**
    *   **O que é:** Skill que audita uma base de código e cria planos de implementação para outros agentes executarem.
    *   **Quando usar:** Para reservar o modelo mais capaz para análise e planejamento, deixando a execução para modelos mais econômicos.
    *   **Licença:** 🟢 **MIT**
*   **[expo/skills](https://github.com/expo/skills)**
    *   **O que é:** Skills oficiais da Expo para orientar agentes de IA em desenvolvimento, publicação, atualização e depuração de aplicativos Expo.
    *   **Quando usar:** Para ajudar agentes a aplicar APIs, ferramentas e práticas recomendadas do ecossistema Expo.
    *   **Licença:** 🟢 **MIT**
*   **[majidmanzarpour/threejs-game-skills](https://github.com/majidmanzarpour/threejs-game-skills)**
    *   **O que é:** Skills para agentes criarem jogos de navegador jogáveis em Three.js, incluindo gameplay, gráficos, interface e QA.
    *   **Quando usar:** Para orientar um agente na construção e revisão de jogos 3D executados no navegador.
    *   **Licença:** 🟢 **MIT**.
*   **[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)**
    *   **O que é:** Skill que combina vistas de pixel art em sprites com aparência 3D que podem ser girados.
    *   **Quando usar:** Para produzir sprites pseudo-3D a partir de desenhos em pixel art.
    *   **Licença:** 🟢 **MIT**.
*   **[kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill)**
    *   **O que é:** Skill de design de logos com processo, princípios, geração de SVG e biblioteca de referências.
    *   **Quando usar:** Para orientar um agente na criação e avaliação de propostas de logo.
    *   **Licença:** 🟢 **MIT**.
*   **[jakubkrehel/make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better)**
    *   **O que é:** Skill de design para refinar interfaces e melhorar sua qualidade visual e interação.
    *   **Quando usar:** Para revisar telas existentes e identificar ajustes de acabamento visual.
    *   **Licença:** 🟢 **MIT**.
*   **[Akxan/ppt-agent-skill](https://github.com/Akxan/ppt-agent-skill)**
    *   **O que é:** Skill para gerar apresentações com estilos visuais, gráficos e exportação para PowerPoint editável.
    *   **Quando usar:** Para transformar um briefing em uma apresentação e iterar sobre os slides com um agente.
    *   **Licença:** 🟢 **MIT**.
*   **[samber/cc-skills](https://github.com/samber/cc-skills)**
    *   **O que é:** Coleção de skills para agentes de programação.
    *   **Quando usar:** Para consultar ou instalar instruções reutilizáveis em fluxos de trabalho com agentes.
    *   **Licença:** 🟢 **MIT**.
*   **[frankxai/awesome-motion-design-agent-skills](https://github.com/frankxai/awesome-motion-design-agent-skills)**
    *   **O que é:** Lista curada de skills e recursos de motion design, incluindo GSAP, Motion, Remotion, Lottie e Rive.
    *   **Quando usar:** Para encontrar instruções de animação web, vídeo programático e revisão de motion.
    *   **Licença:** 🟢 **CC0**.
*   **[Moddingflow/better-design](https://github.com/Moddingflow/better-design)**
    *   **O que é:** Skill de UI/UX e frontend para agentes, com direção de arte, tokens, movimento, acessibilidade e validação visual.
    *   **Quando usar:** Para orientar agentes na implementação e revisão de interfaces web.
    *   **Licença:** 🟢 **MIT**.
*   **[heydamir/unslop](https://github.com/heydamir/unslop)**
    *   **O que é:** Skill para revisar interfaces com aparência genérica de IA e dar a elas uma direção visual mais definida.
    *   **Quando usar:** Para refinar telas geradas em fluxos de programação assistida por IA.
    *   **Licença:** 🟢 **CC BY 4.0**.
*   **[AgriciDaniel/claude-ads](https://github.com/AgriciDaniel/claude-ads)**
    *   **O que é:** Skill para operações de mídia paga em plataformas de anúncios, com auditorias e relatórios baseados em evidências.
    *   **Quando usar:** Para revisar campanhas e organizar análises de anúncios com Claude Code.
    *   **Licença:** 🟢 **MIT**.
*   **[scenario-labs/skills](https://github.com/scenario-labs/skills)**
    *   **O que é:** Skills para agentes que orientam a geração de imagens, vídeo, áudio e modelos 3D pelo Scenario MCP, além de fluxos para ferramentas 3D e engines de jogos.
    *   **Quando usar:** Para conectar agentes ao Scenario MCP ou orientar tarefas de criação em Blender, Maya, ZBrush, Unreal e Unity.
    *   **Licença:** 🟢 **MIT**
*   **[latent-spaces/brag](https://github.com/latent-spaces/brag)**
    *   **O que é:** Skill que transforma um projeto em um vídeo curto de lançamento; inclui a variante mais enxuta `/brag-slim`.
    *   **Quando usar:** Para criar vídeos de apresentação de projetos com animação, música e texto para divulgação.
    *   **Licença:** 🟢 **MIT**
*   **[Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)**
    *   **O que é:** Ferramenta e skill que conecta agentes a fontes da web e plataformas como X, Reddit, YouTube e GitHub.
    *   **Quando usar:** Para configurar acesso a pesquisa e leitura em plataformas que não oferecem uma integração simples ao agente.
    *   **Licença:** 🟢 **MIT**
*   **[akinduroifedayo/Hermes-iOS-sim](https://github.com/akinduroifedayo/Hermes-iOS-sim)**
    *   **O que é:** Plugin para compilar, abrir e iterar visualmente em aplicativos iOS nativos pelo Hermes Desktop e pelo Simulator do Xcode.
    *   **Quando usar:** Para desenvolver e revisar interfaces iOS com builds e previews locais no macOS.
    *   **Licença:** 🟢 **MIT**
*   **[okyssta/hermes-obsidian-memory](https://github.com/okyssta/hermes-obsidian-memory)**
    *   **O que é:** Plugin do Hermes para consultar, pesquisar e editar notas de cofres Obsidian em uma interface desktop ou web.
    *   **Quando usar:** Para navegar pelas notas e relações de um cofre Obsidian diretamente no Hermes.
    *   **Licença:** Não identificada no repositório.
*   **[guberm/hermes-gmail-desktop-plugin](https://github.com/guberm/hermes-gmail-desktop-plugin)**
    *   **O que é:** Pacote de plugin que integra uma interface Gmail ao Hermes Desktop e ao dashboard.
    *   **Quando usar:** Para consultar a implementação de uma integração de e-mail na interface desktop do Hermes.
    *   **Licença:** Não identificada no repositório.
*   **[aydnOktay/hermes-done-bell-](https://github.com/aydnOktay/hermes-done-bell-)**
    *   **O que é:** Plugin do Hermes que avisa quando uma tarefa termina, com notificação do sistema e toque opcional.
    *   **Quando usar:** Para receber um alerta quando o agente concluir uma resposta ou estiver aguardando aprovação.
    *   **Licença:** 🟢 **MIT**
*   **[thealps01-netizen/agent-station](https://github.com/thealps01-netizen/agent-station)**
    *   **O que é:** Plugin somente de leitura para acompanhar agentes, subagentes, comandos em segundo plano e alterações de arquivos no Hermes Desktop.
    *   **Quando usar:** Para inspecionar a atividade e o histórico de edição de um chat do Hermes.
    *   **Licença:** 🟢 **MIT**
*   **[piyushpradhan/flightlog](https://github.com/piyushpradhan/flightlog)**
    *   **O que é:** Plugin que registra etapas de execução do Hermes Agent e sinaliza tarefas que terminaram sem erro aparente, mas podem ter falhado.
    *   **Quando usar:** Para investigar execuções automatizadas e identificar erros, repetições ou desvios de comportamento.
    *   **Licença:** 🟢 **MIT**
*   **[mistrysiddh/web-crawler-spider](https://github.com/mistrysiddh/web-crawler-spider)**
    *   **O que é:** Plugin visual para Hermes Desktop que reage a eventos da interface e à atividade de agentes e subagentes.
    *   **Quando usar:** Para acompanhar visualmente o trabalho do Hermes e sinalizações de comandos arriscados.
    *   **Licença:** 🟢 **MIT**
*   **[irfansofyana/hermes-blogwatcher](https://github.com/irfansofyana/hermes-blogwatcher)**
    *   **O que é:** Plugin para ler e gerenciar inscrições e artigos do Blogwatcher no Hermes Desktop e no dashboard web.
    *   **Quando usar:** Para acompanhar artigos não lidos e gerar resumos sob demanda no Hermes.
    *   **Licença:** Não identificada no repositório.
*   **[austinpickett/hermes-monitoring-dashboard](https://github.com/austinpickett/hermes-monitoring-dashboard)**
    *   **O que é:** Plugin de monitoramento com métricas de hardware, sessões do Hermes, uso de tokens e widgets configuráveis.
    *   **Quando usar:** Para acompanhar recursos do computador e atividade do Hermes em um painel desktop.
    *   **Licença:** Não identificada no repositório.
*   **[goul4rt/lgpd-skills](https://github.com/goul4rt/lgpd-skills)**
    *   **O que é:** Coleção de skills para orientar agentes em tarefas de conformidade relacionadas à LGPD e a normas da ANPD.
    *   **Quando usar:** Como apoio inicial para auditorias e revisão de processos; valide as conclusões com orientação jurídica atualizada.
    *   **Licença:** 🟢 **MIT**.
*   **[ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills)**
    *   **O que é:** Lista curada de skills, ferramentas e recursos para personalizar workflows com Claude.
    *   **Quando usar:** Para descobrir instruções e integrações que ampliam os fluxos de trabalho do Claude.
    *   **Licença:** Não identificada no repositório.
*   **[multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)**
    *   **O que é:** Arquivo de instruções para Claude Code baseado em observações de Andrej Karpathy sobre problemas recorrentes na programação com LLMs.
    *   **Quando usar:** Para orientar um agente a planejar mudanças, entender o código existente e evitar edições precipitadas.
    *   **Licença:** Não identificada no repositório.

---

## 🛠️ Recursos Gerais para Desenvolvedores

*   **[scalar/scalar](https://github.com/scalar/scalar)**
    *   **O que é:** Ferramentas para documentar e explorar APIs com OpenAPI, incluindo referência interativa e cliente de requisições.
    *   **Quando usar:** Para publicar documentação de APIs e testar endpoints a partir de uma especificação OpenAPI.
    *   **Licença:** 🟢 **MIT**
*   **[sindresorhus/awesome](https://github.com/sindresorhus/awesome)**
    *   **O que é:** Índice gigante que aponta para outras listas "Awesome".
    *   **Quando usar:** Para descobrir listas curadas de ferramentas, bibliotecas e recursos sobre um tema.
    *   **Licença:** 🟢 **CC0 (Domínio Público)**
*   **[ripienaar/free-for-dev](https://github.com/ripienaar/free-for-dev)**
    *   **O que é:** Lista de SaaS e APIs com bons *free tiers* para programadores.
    *   **Quando usar:** Para encontrar serviços e APIs com planos gratuitos para um projeto.
    *   **Licença:** Não identificada na raiz do repositório.
*   **[public-apis/public-apis](https://github.com/public-apis/public-apis)**
    *   **O que é:** Catálogo com milhares de APIs públicas.
    *   **Quando usar:** Para pesquisar APIs que possam ser integradas ou usadas em protótipos.
    *   **Licença:** 🟢 **MIT**
*   **[TodePond/GulfOfMexico](https://github.com/TodePond/GulfOfMexico)**
    *   **O que é:** Linguagem de programação experimental com regras intencionalmente absurdas, como arrays indexados a partir de -1 e comandos terminados em exclamação.
    *   **Quando usar:** Para se divertir e explorar conceitos de linguagens de programação.
    *   **Licença:** Não identificada como licença SPDX; o GitHub classifica como **Other**.
*   **[codecrafters-io/build-your-own-x](https://github.com/codecrafters-io/build-your-own-x)**
    *   **O que é:** Coleção de tutoriais para recriar tecnologias populares do zero.
    *   **Quando usar:** Para aprender conceitos de sistemas implementando versões simplificadas.
    *   **Licença:** Não identificada na página do repositório.
*   **[pdfme/pdfme](https://github.com/pdfme/pdfme)**
    *   **O que é:** Biblioteca TypeScript/React para criar PDFs e desenhar templates visualmente.
    *   **Quando usar:** Para gerar documentos PDF em aplicações web ou Node.js.
    *   **Licença:** 🟢 **MIT**
*   **[sudodc2/pinchtab](https://github.com/sudodc2/pinchtab)**
    *   **O que é:** Ferramenta de automação de navegador voltada a agentes, com controle baseado em DOM.
    *   **Quando usar:** Para permitir que agentes inspecionem e controlem páginas em Chromium.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[librepods-org/librepods](https://github.com/librepods-org/librepods)**
    *   **O que é:** Projeto open-source que habilita recursos dos AirPods no Android e Linux.
    *   **Quando usar:** Para acessar controles de ruído, detecção de uso e bateria em dispositivos compatíveis.
    *   **Licença:** 🟠 **GPL v3**
*   **[mobile-next/mobilecli](https://github.com/mobile-next/mobilecli)**
    *   **O que é:** CLI para controlar dispositivos iOS e Android, simuladores e emuladores; inclui uma skill para agentes de programação.
    *   **Quando usar:** Para automatizar operações e testes de aplicativos em dispositivos móveis a partir do terminal ou de um agente.
    *   **Licença:** 🟣 **FSL 1.1**; após dois anos da disponibilização, o software também pode ser usado sob **Apache 2.0**.
*   **[ShareX/ShareX](https://github.com/ShareX/ShareX)**
    *   **O que é:** Aplicação Windows para capturar e gravar a tela e automatizar o envio de arquivos.
    *   **Quando usar:** Para criar capturas, anotações e fluxos de compartilhamento com atalhos.
    *   **Licença:** 🟠 **GPL v3**
*   **[hluk/CopyQ](https://github.com/hluk/CopyQ)**
    *   **O que é:** Gerenciador de área de transferência com histórico, abas e comandos personalizados.
    *   **Quando usar:** Para guardar, pesquisar e reutilizar itens copiados.
    *   **Licença:** 🟠 **GPL v3**
*   **[mifi/lossless-cut](https://github.com/mifi/lossless-cut)**
    *   **O que é:** Editor simples para cortar e juntar vídeo e áudio sem recodificar quando possível.
    *   **Quando usar:** Para fazer edições rápidas preservando os fluxos originais da mídia.
    *   **Licença:** 🟠 **GPL v2**
*   **[localsend/localsend](https://github.com/localsend/localsend)**
    *   **O que é:** Aplicação multiplataforma para compartilhar arquivos na rede local.
    *   **Quando usar:** Para transferir arquivos entre dispositivos sem depender de um serviço em nuvem.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[rustdesk/rustdesk](https://github.com/rustdesk/rustdesk)**
    *   **O que é:** Aplicação de acesso remoto que pode ser hospedada na própria infraestrutura.
    *   **Quando usar:** Para acessar computadores remotamente com controle sobre o servidor de conexão.
    *   **Licença:** 🔴 **AGPL v3**
*   **[GyulyVGC/sniffnet](https://github.com/GyulyVGC/sniffnet)**
    *   **O que é:** Aplicação para monitorar e inspecionar o tráfego de rede.
    *   **Quando usar:** Para visualizar conexões e protocolos usados pela rede local.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[SunshineStream/Sunshine](https://github.com/SunshineStream/Sunshine)**
    *   **O que é:** Servidor self-hosted de streaming de jogos compatível com clientes Moonlight.
    *   **Quando usar:** Para transmitir jogos de um computador para outros dispositivos.
    *   **Licença:** 🟠 **GPL v3**
*   **[imputnet/cobalt](https://github.com/imputnet/cobalt)**
    *   **O que é:** Ferramenta de código aberto para salvar mídia de sites compatíveis.
    *   **Quando usar:** Para baixar conteúdo permitido pelos termos e direitos aplicáveis à fonte.
    *   **Licença:** 🔴 **AGPL v3**
*   **[nholuongut/steg-cloak](https://github.com/nholuongut/steg-cloak)**
    *   **O que é:** Biblioteca JavaScript que oculta mensagens em texto usando caracteres Unicode invisíveis.
    *   **Quando usar:** Para estudar esteganografia textual e mecanismos de ocultação de mensagens.
    *   **Licença:** 🟢 **MIT**.
*   **[realworld-apps/realworld](https://github.com/realworld-apps/realworld)**
    *   **O que é:** Especificação e implementações de referência de uma aplicação social, também conhecida como Conduit.
    *   **Quando usar:** Para comparar implementações full-stack de uma mesma aplicação em diferentes tecnologias.
    *   **Licença:** 🟢 **MIT**
*   **[sahat/hackathon-starter](https://github.com/sahat/hackathon-starter)**
    *   **O que é:** Boilerplate para aplicações web em Node.js com componentes comuns de autenticação e integrações.
    *   **Quando usar:** Para iniciar uma aplicação Node.js sem montar do zero a estrutura básica.
    *   **Licença:** 🟢 **MIT**
*   **[enaqx/awesome-react](https://github.com/enaqx/awesome-react)**
    *   **O que é:** Lista curada de bibliotecas, ferramentas e recursos do ecossistema React.
    *   **Quando usar:** Para descobrir ferramentas e exemplos para projetos React.
    *   **Licença:** Não identificada no repositório.
*   **[massCodeIO/massCode](https://github.com/massCodeIO/massCode)**
    *   **O que é:** Workspace local para snippets, notas, requisições HTTP e ferramentas de desenvolvimento.
    *   **Quando usar:** Para guardar e consultar conhecimento técnico e trechos de código no desktop, inclusive com suporte a agentes via MCP.
    *   **Licença:** 🔴 **AGPL v3**
*   **[hoppscotch/hoppscotch](https://github.com/hoppscotch/hoppscotch)**
    *   **O que é:** Ecossistema open-source para desenvolvimento e teste de APIs, com opções web, desktop e CLI.
    *   **Quando usar:** Para enviar requisições e inspecionar APIs durante o desenvolvimento.
    *   **Licença:** 🟢 **MIT**
*   **[plivo/plivo-examples-node](https://github.com/plivo/plivo-examples-node)**
    *   **O que é:** Exemplos em Node.js para integrar com as APIs da Plivo.
    *   **Quando usar:** Para consultar exemplos de comunicação programática, como envio de SMS.
    *   **Licença:** Não identificada no repositório.
*   **[adrianhajdin/project_mern_memories](https://github.com/adrianhajdin/project_mern_memories)**
    *   **O que é:** Aplicação social em MERN para publicar eventos e memórias.
    *   **Quando usar:** Como referência de aplicação full-stack com React, Node.js, Express e MongoDB.
    *   **Licença:** Não identificada no repositório.
*   **[adrianhajdin/project_chat_application](https://github.com/adrianhajdin/project_chat_application)**
    *   **O que é:** Aplicação de chat em tempo real com React, Node.js, Express e Socket.IO.
    *   **Quando usar:** Para estudar comunicação em tempo real em uma aplicação web full-stack.
    *   **Licença:** Não identificada no repositório.
*   **[JL978/spotify-clone-client](https://github.com/JL978/spotify-clone-client)**
    *   **O que é:** Cliente React que reproduz partes da interface e da experiência do Spotify usando suas APIs.
    *   **Quando usar:** Para estudar integração de uma aplicação React com a Spotify API e Web Playback SDK.
    *   **Licença:** 🟢 **MIT**
*   **[muhammed/mini-player](https://github.com/muhammed/mini-player)**
    *   **O que é:** Mini player de música com interface web.
    *   **Quando usar:** Como referência para implementar controles e visualização de reprodução de áudio.
    *   **Licença:** Não identificada no repositório.
*   **[CleverProgrammers/zoom-clone](https://github.com/CleverProgrammers/zoom-clone)**
    *   **O que é:** Projeto demonstrativo de uma aplicação de videoconferência inspirada no Zoom.
    *   **Quando usar:** Para explorar a estrutura de uma aplicação de comunicação por vídeo.
    *   **Licença:** Não identificada no repositório.
*   **[oldboyxx/jira_clone](https://github.com/oldboyxx/jira_clone)**
    *   **O que é:** Clone simplificado do Jira com cliente React e API em Node.js/TypeScript.
    *   **Quando usar:** Como referência para interfaces de gestão de projetos e tarefas.
    *   **Licença:** 🟢 **MIT**
*   **[rcdexta/react-trello](https://github.com/rcdexta/react-trello)**
    *   **O que é:** Componentes para incorporar um quadro Kanban em aplicações React.
    *   **Quando usar:** Para adicionar um quadro de tarefas personalizável a uma aplicação.
    *   **Licença:** 🟢 **MIT**
*   **[google/google-authenticator](https://github.com/google/google-authenticator)**
    *   **O que é:** Aplicação e componentes para gerar códigos de autenticação de dois fatores.
    *   **Quando usar:** Como referência para autenticação baseada em TOTP em dispositivos móveis.
    *   **Licença:** 🟢 **Apache 2.0**
    *   **Status:** Arquivado no GitHub.
*   **[VROOM-Project/vroom](https://github.com/VROOM-Project/vroom)**
    *   **O que é:** Otimizador de rotas para problemas de roteamento de veículos.
    *   **Quando usar:** Para calcular rotas eficientes considerando veículos, tarefas e restrições.
    *   **Licença:** 🟢 **BSD-2-Clause**
*   **[axllent/mailpit](https://github.com/axllent/mailpit)**
    *   **O que é:** Ferramenta de teste de e-mail e SMTP com interface web e API para desenvolvedores.
    *   **Quando usar:** Para capturar e inspecionar localmente os e-mails enviados pela aplicação durante o desenvolvimento e os testes.
    *   **Licença:** 🟢 **MIT**
*   **[devlikeapro/waha](https://github.com/devlikeapro/waha)**
    *   **O que é:** WAHA (WhatsApp HTTP API) em formato REST.
    *   **Quando usar:** Para integrar envio e recebimento de mensagens do WhatsApp em uma aplicação ou automação.
    *   **Licença:** 🟢 **Apache 2.0** para o núcleo; funcionalidades Enterprise podem ter licença comercial própria.
*   **[louislam/uptime-kuma](https://github.com/louislam/uptime-kuma)**
    *   **O que é:** Monitorização de uptime com interface fluida.
    *   **Quando usar:** Para acompanhar a disponibilidade de sites, APIs e serviços em uma instância própria.
    *   **Licença:** 🟢 **MIT** (Pode usá-lo livremente ou cobrar para alojar painéis de estado para clientes).
*   **[restic/restic](https://github.com/restic/restic)**
    *   **O que é:** Utilitário de backups ultra-seguro em Go.
    *   **Quando usar:** Para criar cópias de segurança e restaurar dados em armazenamentos locais ou remotos.
    *   **Licença:** 🟢 **BSD-2-Clause**
*   **[DigitalPlatDev/FreeDomain](https://github.com/DigitalPlatDev/FreeDomain)**
    *   **O que é:** Serviço para registar nomes de domínio gratuitamente.
    *   **Quando usar:** Para obter um domínio gratuito para projetos pessoais, testes ou aprendizagem.
    *   **Licença:** 🔴 **AGPL v3** (os domínios continuam sujeitos às regras da ICANN e dos registradores).
*   **[reacherhq/check-if-email-exists](https://github.com/reacherhq/check-if-email-exists)**
    *   **O que é:** Verificador de emails assíncrono via SMTP.
    *   **Quando usar:** Para verificar endereços de e-mail em cadastros ou listas antes de enviar mensagens.
    *   **Licença:** 🟢 **MIT**.
*   **[pranshuparmar/witr](https://github.com/pranshuparmar/witr)**
    *   **O que é:** CLI para diagnosticar a árvore de arranque de processos.
    *   **Quando usar:** Para investigar qual processo iniciou outro e entender a cadeia de execução.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[nilbuild/developer-roadmap](https://github.com/nilbuild/developer-roadmap)**
    *   **O que é:** Guias, recursos educativos e mapas (*roadmaps*) interativos e passo a passo criados para auxiliar os programadores no crescimento das suas carreiras, cobrindo vertentes como *front-end*, *back-end*, inteligência artificial e até o Claude Code.
    *   **Quando usar:** Para planejar o aprendizado e acompanhar competências de desenvolvimento que pretende adquirir.
    *   **Licença:** Não identificada no repositório.
*   **[EbookFoundation/free-programming-books](https://github.com/EbookFoundation/free-programming-books)**
    *   **O que é:** Uma imensa lista curada contendo milhares de livros e recursos gratuitos sobre programação. Possui coleções separadas por língua, abrigando mais de 170 livros e 300 cursos apenas na secção dedicada a português.
    *   **Quando usar:** Para encontrar livros, cursos e outros materiais gratuitos de programação por assunto ou idioma.
    *   **Licença:** 🟢 **CC-BY-4.0** (Conteúdo educacional em licença livre de partilha).
*   **[donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer)**
    *   **O que é:** Um repositório que serve de guia intensivo para quem pretende perceber como as aplicações em grande escala (apps gigantes) são desenhadas e como aguentam milhares (ou milhões) de utilizadores simultâneos.
    *   **Quando usar:** Para estudar arquitetura de sistemas distribuídos e preparar-se para entrevistas de system design.
    *   **Licença:** 🟢 **CC BY 4.0** (licença do conteúdo).
*   **[jlevy/the-art-of-command-line](https://github.com/jlevy/the-art-of-command-line)**
    *   **O que é:** Um guia compilado numa única página (com tradução para português) idealizado para ensinar de forma prática o uso de comandos e atalhos essenciais no terminal.
    *   **Quando usar:** Para consultar comandos e atalhos de terminal durante tarefas de desenvolvimento ou administração.
    *   **Licença:** 🟢 **CC-BY-SA** (Documentação livre e aberta à comunidade).
*   **[practical-tutorials/project-based-learning](https://github.com/practical-tutorials/project-based-learning)**
    *   **O que é:** Uma coleção organizada de tutoriais que assentam no desenvolvimento completo de projetos.
    *   **Quando usar:** Para escolher projetos práticos e aprender construindo aplicações completas.
    *   **Licença:** 🟢 **MIT** (Os links apontam para projetos de diversas origens, mas a curadoria possui permissões abertas).
*   **[jwasham/coding-interview-university](https://github.com/jwasham/coding-interview-university)**
    *   **O que é:** Plano de estudos de ciência da computação para quem quer se preparar para trabalhar como engenheiro de software.
    *   **Quando usar:** Para organizar uma rotina autodidata de estudos técnicos e preparação para entrevistas.
    *   **Licença:** 🟢 **CC BY-SA 4.0**.
*   **[getify/You-Dont-Know-JS](https://github.com/getify/You-Dont-Know-JS)**
    *   **O que é:** Série de livros que explora em profundidade a linguagem JavaScript.
    *   **Quando usar:** Para estudar conceitos e comportamentos da linguagem além do uso básico.
    *   **Licença:** **CC BY-NC-ND 4.0**; uso não comercial e sem distribuição de adaptações.
*   **[trimstray/the-book-of-secret-knowledge](https://github.com/trimstray/the-book-of-secret-knowledge)**
    *   **O que é:** Coleção de listas, manuais, cheatsheets, ferramentas de linha de comando e recursos técnicos.
    *   **Quando usar:** Para descobrir utilitários e referências para desenvolvimento, operações e segurança.
    *   **Licença:** 🟢 **MIT**.
*   **[yangshun/tech-interview-handbook](https://github.com/yangshun/tech-interview-handbook)**
    *   **O que é:** Materiais curados para preparação de entrevistas técnicas de engenharia de software.
    *   **Quando usar:** Para revisar algoritmos, currículo e tópicos comuns em processos seletivos.
    *   **Licença:** 🟢 **MIT**.
*   **[trekhleb/javascript-algorithms](https://github.com/trekhleb/javascript-algorithms)**
    *   **O que é:** Implementações de algoritmos e estruturas de dados em JavaScript, acompanhadas de explicações.
    *   **Quando usar:** Para estudar algoritmos, estruturas de dados e suas aplicações em JavaScript.
    *   **Licença:** 🟢 **MIT**.
*   **[Chalarangelo/30-seconds-of-code](https://github.com/Chalarangelo/30-seconds-of-code)**
    *   **O que é:** Coleção de artigos e exemplos curtos para aprender conceitos e técnicas de programação.
    *   **Quando usar:** Para consultar rapidamente padrões e exemplos de código em diferentes tecnologias.
    *   **Licença:** 🟢 **CC BY 4.0**.
*   **[github/gitignore](https://github.com/github/gitignore)**
    *   **O que é:** Coleção oficial de modelos de `.gitignore` para linguagens, ferramentas e ambientes de desenvolvimento.
    *   **Quando usar:** Para escolher arquivos ignorados adequados ao stack de um repositório.
    *   **Licença:** 🟢 **CC0-1.0**.
*   **[freeCodeCamp/freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp)**
    *   **O que é:** Código-fonte e currículo da plataforma gratuita de aprendizado de programação freeCodeCamp.
    *   **Quando usar:** Para estudar desenvolvimento web, matemática e ciência da computação por meio de lições e projetos.
    *   **Licença:** 🟢 **BSD 3-Clause** para o software; a licença do material curricular não foi identificada nesta revisão.
*   **[microsoft/markitdown](https://github.com/microsoft/markitdown)**
    *   **O que é:** Ferramenta Python para converter arquivos e documentos, incluindo formatos do Office, em Markdown.
    *   **Quando usar:** Para preparar documentos para leitura, busca ou processamento por ferramentas e modelos de IA.
    *   **Licença:** 🟢 **MIT**.
*   **[chrisgreg/boop](https://github.com/chrisgreg/boop)**
    *   **O que é:** Uma caixa de entrada de notificações minúscula e *self-hosted* para programadores. Funciona com um único binário Go e envia alertas diretamente do seu servidor para a rede de notificações da Apple (APNs), sem recurso a contas ou serviços de terceiros.
    *   **Quando usar:** Quando pretender ser alertado no seu telemóvel sempre que ocorrer um evento crítico nas suas aplicações, mantendo a infraestrutura sob o seu controlo e sem qualquer telemetria.
    *   **Licença:** 🟢 **MIT** (Totalmente permissivo para qualquer uso).
*   **[aws/aws-emulator](https://github.com/aws/aws-emulator)**
    *   **O que é:** Emulador local das APIs da AWS, que permite testar aplicações sem enviar chamadas reais para a AWS nem precisar de uma conta.
    *   **Quando usar:** Para desenvolver e testar integrações com serviços AWS localmente ou em CI, apontando a AWS CLI ou os SDKs para o emulador.
    *   **Licença:** 🟢 **CC0-1.0** (Domínio público).
*   **[gitleaks/gitleaks](https://github.com/gitleaks/gitleaks)**
    *   **O que é:** Ferramenta que detecta segredos, como senhas, chaves de API e tokens, em arquivos e no histórico Git.
    *   **Quando usar:** Para verificar repositórios localmente ou incluir a detecção de segredos em hooks de pre-commit e pipelines de CI.
    *   **Licença:** 🟢 **MIT** (O projeto está completo; futuras versões serão focadas em correções de segurança).
*   **[aquasecurity/trivy](https://github.com/aquasecurity/trivy)**
    *   **O que é:** Scanner de segurança para encontrar vulnerabilidades, configurações incorretas e segredos em imagens de contêiner, repositórios, Kubernetes e outros alvos.
    *   **Quando usar:** Para verificar dependências, imagens e infraestrutura como código durante o desenvolvimento ou em pipelines de CI.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[zaproxy/zaproxy](https://github.com/zaproxy/zaproxy)**
    *   **O que é:** Scanner de aplicações web que ajuda a identificar vulnerabilidades automaticamente e também oferece recursos para testes manuais de segurança.
    *   **Quando usar:** Para testar a segurança de aplicações web durante o desenvolvimento ou em avaliações de *pentest*.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[getopenscreen/openscreen](https://github.com/getopenscreen/openscreen)**
    *   **O que é:** Aplicativo open-source para gravar a tela com aceleração por GPU e sem marcas d'água.
    *   **Quando usar:** Para gravar demonstrações de software e capturas de tela em Windows, macOS ou Linux.
    *   **Licença:** 🟢 **MIT**.
*   **[net-merge/net-merge](https://github.com/net-merge/net-merge)**
    *   **O que é:** Ferramenta para combinar conexões de internet e distribuir tráfego entre redes disponíveis.
    *   **Quando usar:** Para agregar conexões Wi-Fi, Ethernet, dados móveis ou tethering em dispositivos compatíveis.
    *   **Licença:** 🟢 **MIT**.
*   **[xevrion/hatchzip](https://github.com/xevrion/hatchzip)**
    *   **O que é:** Aplicativo desktop e CLI para extrair arquivos compactados, incluindo arquivos divididos em partes.
    *   **Quando usar:** Para abrir arquivos ZIP, 7z, RAR e tar sem precisar de espaço temporário adicional para uma cópia completa.
    *   **Licença:** 🟢 **Apache 2.0**.

---

## 🚀 Alternativas SaaS, Backend & Infraestrutura de Apps

Atenção especial nesta categoria, pois muitas destas empresas sobrevivem vendendo as versões *cloud* pagas e utilizam licenças protetivas no código aberto para impedir que gigantes como a AWS (ou você) as transformem num SaaS concorrente de graça.

*   **[gitroomhq/postiz-app](https://github.com/gitroomhq/postiz-app)**
    *   **O que é:** Plataforma de código aberto para agendamento e gestão de redes sociais.
    *   **Quando usar:** Centralizar a publicação de conteúdo em diferentes canais.
    *   **Licença:** 🔴 **AGPL v3**.
*   **[calcom/cal.diy](https://github.com/calcom/cal.diy)**
    *   **O que é:** Plataforma open-source de agendamento de reuniões, atualmente apresentada como Cal.diy.
    *   **Quando usar:** Para hospedar uma solução de agendamento de reuniões ou integrar reservas em uma aplicação.
    *   **Licença:** 🟢 **MIT**.
*   **[refinedev/refine](https://github.com/refinedev/refine)**
    *   **O que é:** Meta-framework em React para construir CRMs e Dashboards.
    *   **Quando usar:** Para acelerar a criação de CRMs, dashboards e aplicações administrativas em React.
    *   **Licença:** 🟢 **MIT** (100% permissivo para construir os seus SaaS comerciais).
*   **[payloadcms/payload](https://github.com/payloadcms/payload)**
    *   **O que é:** Headless CMS moderno com base em Node e React.
    *   **Quando usar:** Para gerir conteúdo de sites e aplicações por meio de um CMS integrado ao ecossistema Node e React.
    *   **Licença:** 🟢 **MIT** (Anteriormente era restritivo, mas agora é livre para uso comercial irrestrito).
*   **[vercel/next-forge](https://github.com/vercel/next-forge)**
    *   **O que é:** Template de monorepo com Turborepo para iniciar aplicações Next.js prontas para produção.
    *   **Quando usar:** Para começar um SaaS ou aplicação web Next.js com uma estrutura de monorepo já preparada.
    *   **Licença:** 🟢 **MIT**
*   **[supabase/supabase](https://github.com/supabase/supabase)**
    *   **O que é:** A alternativa ao Firebase com Postgres.
    *   **Quando usar:** Para usar PostgreSQL como backend de aplicações sem montar todos os serviços separadamente.
    *   **Licença:** 🟢 **Apache 2.0** (Alojamento e comercialização do seu código são totalmente seguros).
*   **[baserow/baserow](https://github.com/baserow/baserow)**
    *   **O que é:** Plataforma no-code de dados para criar bases, automações, aplicações e dashboards, disponível na nuvem ou em instalação própria.
    *   **Quando usar:** Para montar aplicações e fluxos sobre dados estruturados ou usar uma alternativa ao Airtable.
    *   **Licença:** 🟢 **MIT** fora de `docs/`, `premium/` e `enterprise/`; a documentação usa CC BY-SA 4.0 e os diretórios especiais têm termos próprios.
*   **[umami-software/umami](https://github.com/umami-software/umami)**
    *   **O que é:** Web analytics simples e focado em privacidade.
    *   **Quando usar:** Para acompanhar o tráfego de sites com analytics focado em privacidade.
    *   **Licença:** 🟢 **MIT** (Pode usá-lo ou até mesmo criar um SaaS e vender analíticas web com a plataforma deles por trás).
*   **[triggerdotdev/trigger.dev](https://github.com/triggerdotdev/trigger.dev)**
    *   **O que é:** Orquestrador de tarefas (*background jobs*) em código.
    *   **Quando usar:** Para executar tarefas demoradas, agendadas ou acionadas por eventos fora do ciclo de uma requisição web.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[fleetbase/fleetbase](https://github.com/fleetbase/fleetbase)**
    *   **O que é:** Sistema logístico (gestão de frotas e e-commerce).
    *   **Quando usar:** Para estudar ou operar aplicações de gestão de frotas e processos logísticos.
    *   **Licença:** 🔴 **AGPL v3**.
*   **[medusajs/medusa](https://github.com/medusajs/medusa)**
    *   **O que é:** Plataforma de comércio digital com framework para lojas, marketplaces e operações B2B ou DTC.
    *   **Quando usar:** Para adicionar catálogo, carrinho, pedidos e pagamentos a uma solução de e-commerce personalizada.
    *   **Licença:** 🟢 **MIT** fora dos materiais identificados como Enterprise, que exigem licença comercial.
*   **[n8n-io/n8n](https://github.com/n8n-io/n8n)**
    *   **O que é:** Ferramenta *self-hosted* de automação e fluxos de trabalho (estilo Zapier).
    *   **Quando usar:** Para conectar serviços e automatizar workflows em uma instalação própria.
    *   **Licença:** 🟣 **Sustainable Use License (fair-code)**; restringe oferecer o próprio n8n como serviço hospedado ou gerido. Ficheiros Enterprise têm licença separada; consulte o LICENSE.
*   **[activepieces/activepieces](https://github.com/activepieces/activepieces)**
    *   **O que é:** Plataforma de automação de workflows e agentes de IA, com conectores para serviços e ferramentas MCP.
    *   **Quando usar:** Para conectar aplicações e automatizar processos visuais sem escrever integrações do zero.
    *   **Licença:** 🟢 **MIT** fora dos diretórios Enterprise indicados no LICENSE, que têm termos próprios.
*   **[twentyhq/twenty](https://github.com/twentyhq/twenty)**
    *   **O que é:** CRM de código aberto em Postgres.
    *   **Quando usar:** Para organizar contatos, contas e processos comerciais em um CRM próprio.
    *   **Licença:** 🔴 **AGPL v3** para a maior parte do código; ficheiros marcados Enterprise têm licença comercial e alguns pacotes usam MIT.
*   **[chatwoot/chatwoot](https://github.com/chatwoot/chatwoot)**
    *   **O que é:** Plataforma de atendimento de mensagens omnicanal.
    *   **Quando usar:** Para centralizar conversas de suporte ao cliente em diferentes canais.
    *   **Licença:** 🟢 **MIT** fora de `enterprise/`; a pasta Enterprise e componentes de terceiros têm termos próprios.
*   **[mrifqidaffaaditya/WA-AKG](https://github.com/mrifqidaffaaditya/WA-AKG)**
    *   **O que é:** Um *gateway* e painel de controlo de WhatsApp *self-hosted*, desenvolvido com Next.js 15, Baileys e Prisma.
    *   **Quando usar:** Quando pretender gerir a sua própria infraestrutura de envio e receção de mensagens de WhatsApp, evitando os custos de APIs pagas de terceiros.
    *   **Licença:** 🟢 **MIT** (Totalmente permissivo para uso pessoal e comercial).
*   **[croffasia/itsaplan](https://github.com/croffasia/itsaplan)**
    *   **O que é:** Uma alternativa de código aberto ao Linear, Jira, Trello e Plane para gestão de projetos, com acompanhamento de tarefas concebido de raiz para que agentes de IA trabalhem ao lado da equipa.
    *   **Quando usar:** Quando necessitar de gerir o desenvolvimento de software e quiser integrar assistentes autónomos nas suas tarefas através de REST API, *webhooks* ou MCP.
    *   **Licença:** 🔴 **AGPL v3** (Livre para alojar e gerir a sua própria equipa, mas não pode ser redistribuído como um SaaS comercial proprietário sem abrir o código).
*   **[logto-io/logto](https://github.com/logto-io/logto)**
    *   **O que é:** Infraestrutura de autenticação e autorização para aplicações SaaS, com OIDC, OAuth 2.1, SSO e controle de acesso por papéis.
    *   **Quando usar:** Para implementar login, gestão de identidade e controle de acesso em aplicações e produtos multi-tenant.
    *   **Licença:** 🟡 **MPL 2.0** (Pode usar comercialmente; alterações diretas ao código coberto pela licença devem permanecer abertas).
*   **[getlago/lago](https://github.com/getlago/lago)**
    *   **O que é:** Plataforma de medição de uso e faturação por consumo, com gestão de subscrições, pagamentos e análise de receita.
    *   **Quando usar:** Para implementar cobrança baseada no uso ou gerir subscrições e faturação num produto SaaS.
    *   **Licença:** 🔴 **AGPL v3** (A oferta como serviço de uma versão modificada pode exigir a disponibilização do código-fonte correspondente).
*   **[corvo-technology/corvo-nfse](https://github.com/corvo-technology/corvo-nfse)**
    *   **O que é:** API REST e servidor MCP, self-hosted ou cloud, para emitir NFS-e brasileira; NF-e e NFC-e estão disponíveis em homologação.
    *   **Quando usar:** Para integrar emissão e gestão de notas fiscais a um SaaS, ERP ou backend, usando SDKs e webhooks.
    *   **Licença:** 🔴 **AGPL v3**
*   **[postalserver/postal](https://github.com/postalserver/postal)**
    *   **O que é:** Plataforma de entrega de e-mails para envio e receção, que pode ser alojada na própria infraestrutura.
    *   **Quando usar:** Para operar um serviço próprio de entrega de e-mails transacionais ou de entrada.
    *   **Licença:** 🟢 **MIT**
*   **[papermark/papermark](https://github.com/papermark/papermark)**
    *   **O que é:** Plataforma para compartilhar documentos com analytics e salas de dados virtuais.
    *   **Quando usar:** Para enviar documentos a clientes e acompanhar visualizações.
    *   **Licença:** 🔴 **AGPL v3** fora de `ee/` e `app/(ee)/`; esses diretórios têm licença comercial separada.
*   **[coollabsio/coolify](https://github.com/coollabsio/coolify)**
    *   **O que é:** Plataforma self-hosted para implantar aplicações, bancos de dados e serviços em servidores próprios.
    *   **Quando usar:** Para hospedar projetos e gerenciar implantações sem depender de um PaaS externo.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[denoland/celld](https://github.com/denoland/celld)**
    *   **O que é:** Daemon open-source para executar aplicações Cloudflare Workers e Durable Objects em infraestrutura própria.
    *   **Quando usar:** Para hospedar Workers com armazenamento e estado distribuídos sob seu controle.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[windmill-labs/windmill](https://github.com/windmill-labs/windmill)**
    *   **O que é:** Plataforma code-first para workflows, aplicações internas e automações.
    *   **Quando usar:** Para transformar scripts em workflows e ferramentas internas com interface e agendamento.
    *   **Licença:** 🔴 **AGPL v3** para o código-fonte compilado sem a flag Enterprise; clientes e especificações também incluem ficheiros Apache 2.0. Recursos Enterprise e a Community Edition publicada têm termos comerciais adicionais.
*   **[nextify-limited/saasfly](https://github.com/nextify-limited/saasfly)**
    *   **O que é:** Boilerplate open-source para iniciar aplicações SaaS com Next.js.
    *   **Quando usar:** Para começar um produto SaaS com estrutura inicial e funcionalidades comuns.
    *   **Licença:** 🟢 **MIT**
*   **[melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM)**
    *   **O que é:** CRM self-hosted para vendas pelo WhatsApp, com agentes de IA e suporte a MCP.
    *   **Quando usar:** Para gerir leads e conversas comerciais em um fluxo integrado ao WhatsApp.
    *   **Licença:** 🟢 **MIT**
*   **[gotify/server](https://github.com/gotify/server)**
    *   **O que é:** Servidor self-hosted para envio e recebimento de notificações em tempo real.
    *   **Quando usar:** Para encaminhar notificações de aplicações e serviços para clientes Gotify.
    *   **Licença:** 🟢 **MIT**.
*   **[go-vikunja/vikunja](https://github.com/go-vikunja/vikunja)**
    *   **O que é:** Gerenciador de tarefas self-hosted com listas, quadros e visualizações de projeto.
    *   **Quando usar:** Para organizar tarefas e projetos em uma instância sob seu controle.
    *   **Licença:** 🔴 **AGPL v3**
*   **[GlitchTip/GlitchTip](https://github.com/GlitchTip/GlitchTip)**
    *   **O que é:** Plataforma de monitoramento de erros compatível com o SDK do Sentry.
    *   **Quando usar:** Para acompanhar exceções e problemas de desempenho em aplicações.
    *   **Licença:** Consulte o arquivo de licença do projeto.
*   **[floci-io/floci](https://github.com/floci-io/floci)**
    *   **O que é:** Família de emuladores locais de serviços de nuvem, incluindo AWS.
    *   **Quando usar:** Para testar integrações com serviços cloud em desenvolvimento e CI.
    *   **Licença:** 🟢 **MIT**
*   **[OpnForm/OpnForm](https://github.com/OpnForm/OpnForm)**
    *   **O que é:** Construtor open-source de formulários online.
    *   **Quando usar:** Para criar formulários e coletar respostas em uma aplicação própria.
    *   **Licença:** 🔴 **AGPL v3** no núcleo; o diretório Enterprise tem licença separada.
*   **[Tencent/WeKnora](https://github.com/Tencent/WeKnora)**
    *   **O que é:** Plataforma de conhecimento com LLM para indexar documentos, responder perguntas e manter uma wiki.
    *   **Quando usar:** Para criar uma base de conhecimento pesquisável com recuperação RAG.
    *   **Licença:** 🟢 **MIT**; componentes de terceiros mantêm as respetivas licenças.
*   **[benvinegar/counterscale](https://github.com/benvinegar/counterscale)**
    *   **O que é:** Plataforma de analytics web executada na própria conta Cloudflare.
    *   **Quando usar:** Para acompanhar métricas de tráfego sem depender de uma plataforma hospedada por terceiros.
    *   **Licença:** 🟢 **MIT**
*   **[DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym)**
    *   **O que é:** Rastreador self-hosted de treinos e peso corporal, com rotinas, histórico e mapa muscular.
    *   **Quando usar:** Para acompanhar treinos mantendo os dados em uma instância própria.
    *   **Licença:** 🔴 **AGPL v3**
*   **[yikart/AiToEarn](https://github.com/yikart/AiToEarn)**
    *   **O que é:** Agente de marketing de conteúdo que ajuda a criar e distribuir publicações em diferentes plataformas.
    *   **Quando usar:** Para automatizar partes do fluxo de produção e publicação de conteúdo.
    *   **Licença:** 🟢 **MIT**
*   **[TryGhost/Ghost](https://github.com/TryGhost/Ghost)**
    *   **O que é:** Plataforma de publicação para sites, blogs e newsletters.
    *   **Quando usar:** Para publicar conteúdo e gerir assinaturas em uma plataforma própria.
    *   **Licença:** 🟢 **MIT**
*   **[requarks/wiki](https://github.com/requarks/wiki)**
    *   **O que é:** Plataforma de wiki e gestão de documentação.
    *   **Quando usar:** Para organizar documentação interna ou pública em uma instância própria.
    *   **Licença:** 🔴 **AGPL v3**
*   **[meta/docusaurus](https://github.com/meta/docusaurus)**
    *   **O que é:** Gerador de sites estáticos com recursos voltados à documentação.
    *   **Quando usar:** Para criar e publicar documentação de projetos e produtos.
    *   **Licença:** 🟢 **MIT**
*   **[invoiceninja/invoiceninja](https://github.com/invoiceninja/invoiceninja)**
    *   **O que é:** Plataforma de faturamento, propostas e gestão de clientes.
    *   **Quando usar:** Para administrar cobranças e documentos comerciais em uma instalação própria.
    *   **Licença:** Elastic License 2.0 (source-available)
*   **[cortezaproject/corteza](https://github.com/cortezaproject/corteza)**
    *   **O que é:** Plataforma low-code para aplicações de negócio, incluindo CRM.
    *   **Quando usar:** Para montar soluções empresariais personalizadas com pouco código.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[strapi/strapi](https://github.com/strapi/strapi)**
    *   **O que é:** CMS headless para criar APIs de conteúdo.
    *   **Quando usar:** Para gerir conteúdo separado da interface que o consome.
    *   **Licença:** 🟢 **MIT** na Community Edition; os componentes Enterprise têm licença separada.
*   **[basir/amazona](https://github.com/basir/amazona)**
    *   **O que é:** Projeto de e-commerce de demonstração inspirado em uma loja online.
    *   **Quando usar:** Para estudar a implementação de uma loja full-stack em JavaScript.
    *   **Licença:** Não identificada no repositório.
*   **[metabase/metabase](https://github.com/metabase/metabase)**
    *   **O que é:** Plataforma de business intelligence e exploração visual de dados.
    *   **Quando usar:** Para criar consultas, análises e dashboards sobre bases de dados.
    *   **Licença:** AGPL v3 no núcleo; componentes podem ter licenças diferentes.
*   **[grafana/grafana](https://github.com/grafana/grafana)**
    *   **O que é:** Plataforma de dashboards, visualização e observabilidade.
    *   **Quando usar:** Para acompanhar métricas, logs e dados de diferentes fontes.
    *   **Licença:** 🔴 **AGPL v3**
*   **[bitwarden/server](https://github.com/bitwarden/server)**
    *   **O que é:** Código do servidor da plataforma de gestão de senhas Bitwarden.
    *   **Quando usar:** Para estudar ou operar componentes de uma instalação Bitwarden própria.
    *   **Licença:** 🔴 **AGPL v3** por padrão; ficheiros em `bitwarden_license/` usam Bitwarden License v1.
*   **[dittofeed/dittofeed](https://github.com/dittofeed/dittofeed)**
    *   **O que é:** Plataforma open-source de engajamento de clientes para automatizar mensagens por e-mail, SMS, notificações push e outros canais.
    *   **Quando usar:** Para criar jornadas de comunicação transacional ou de marketing em uma infraestrutura própria.
    *   **Licença:** 🟢 **MIT**
*   **[frappe/crm](https://github.com/frappe/crm)**
    *   **O que é:** CRM open-source para gerenciar leads, contatos, oportunidades e atividades comerciais.
    *   **Quando usar:** Para acompanhar o processo de vendas em uma instância própria.
    *   **Licença:** 🔴 **AGPL v3**
*   **[ArnasDon/wacrm](https://github.com/ArnasDon/wacrm)**
    *   **O que é:** CRM auto-hospedável para WhatsApp Business, com caixa de entrada compartilhada, contatos, funis de vendas, campanhas e automações.
    *   **Quando usar:** Para organizar conversas comerciais do WhatsApp e acompanhar vendas em uma instalação própria.
    *   **Licença:** 🟢 **MIT**
*   **[instantdb/instant](https://github.com/instantdb/instant)**
    *   **O que é:** Backend para aplicações com autenticação, permissões, armazenamento, presença e sincronização de dados em tempo real.
    *   **Quando usar:** Para acelerar aplicações web e projetos construídos com assistência de IA sem montar cada serviço separadamente.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[nhost/nhost](https://github.com/nhost/nhost)**
    *   **O que é:** Plataforma open-source baseada em PostgreSQL, Hasura GraphQL, autenticação, armazenamento e funções serverless.
    *   **Quando usar:** Como backend gerenciado ou auto-hospedável para aplicações que precisam de APIs GraphQL e serviços integrados.
    *   **Licença:** 🟢 **MIT**
*   **[makeplane/plane](https://github.com/makeplane/plane)**
    *   **O que é:** Plataforma de gestão de projetos com tarefas, sprints, documentos e triagem de solicitações.
    *   **Quando usar:** Para organizar o trabalho de uma equipe em uma instância própria ou hospedada.
    *   **Licença:** 🔴 **AGPL v3**.
*   **[nocodb/nocodb](https://github.com/nocodb/nocodb)**
    *   **O que é:** Plataforma no-code que oferece uma interface de planilha para bancos de dados e permite criar aplicações internas e automações.
    *   **Quando usar:** Para explorar e organizar dados em tabelas, conectando bancos próprios ou importando planilhas.
    *   **Licença:** 🟣 **Sustainable Use License**; permite uso interno e pessoal/não comercial, com restrições para distribuição comercial.
*   **[rmyndharis/OpenWA](https://github.com/rmyndharis/OpenWA)**
    *   **O que é:** Gateway self-hosted que disponibiliza uma API para integrar aplicações e automações ao WhatsApp.
    *   **Quando usar:** Para prototipar integrações de mensagens em uma infraestrutura própria, observando as regras da plataforma.
    *   **Licença:** 🟢 **MIT**.
*   **[youpi-pg/YouPI-PG](https://github.com/youpi-pg/YouPI-PG)**
    *   **O que é:** Gateway self-hosted de pagamentos UPI e COD com QR dinâmico, checkout JavaScript e verificação de pagamentos.
    *   **Quando usar:** Para estudar o fluxo ou testar em ambiente isolado; o próprio projeto se declara experimental e não certificado para produção.
    *   **Licença:** Não identificada no repositório.

---

## 🕷️ Extração de Dados & Automação

*   **[firecrawl/firecrawl-mcp-server](https://github.com/firecrawl/firecrawl-mcp-server)**
    *   **O que é:** Servidor MCP do Firecrawl para busca, extração e rastreamento de páginas.
    *   **Quando usar:** Fornecer conteúdo web a agentes em coletas autorizadas.
    *   **Licença:** 🟢 **MIT**.
*   **[exa-labs/exa-mcp-server](https://github.com/exa-labs/exa-mcp-server)**
    *   **O que é:** Servidor MCP para pesquisa na web com a Exa.
    *   **Quando usar:** Adicionar busca web a fluxos de agentes.
    *   **Licença:** 🟢 **MIT**.
*   **[taylorwilsdon/google_workspace_mcp](https://github.com/taylorwilsdon/google_workspace_mcp)**
    *   **O que é:** Servidor MCP para serviços do Google Workspace.
    *   **Quando usar:** Integrar documentos, agenda e outros serviços do Workspace a agentes.
    *   **Licença:** 🟢 **MIT**.
*   **[resend/resend-mcp](https://github.com/resend/resend-mcp)**
    *   **O que é:** Servidor MCP da Resend para operações de e-mail.
    *   **Quando usar:** Integrar recursos de envio de e-mails a agentes.
    *   **Licença:** 🟢 **MIT**.
*   **[czlonkowski/n8n-mcp](https://github.com/czlonkowski/n8n-mcp)**
    *   **O que é:** Servidor MCP para consultar nós e construir workflows n8n.
    *   **Quando usar:** Auxiliar agentes a montar e validar automações.
    *   **Licença:** 🟢 **MIT**.
*   **[microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)**
    *   **O que é:** Servidor MCP do Playwright para controlar navegadores.
    *   **Quando usar:** Permitir testes e navegação de aplicações por agentes.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling)**
    *   **O que é:** Framework Python de web scraping adaptativo, com recursos para lidar com mudanças no HTML e mecanismos anti-bot.
    *   **Quando usar:** Para extrair dados de páginas web que mudam com frequência em coletas autorizadas.
    *   **Licença:** 🟢 **BSD 3-Clause**.
*   **[gosom/google-maps-scraper](https://github.com/gosom/google-maps-scraper)**
    *   **O que é:** Raspa dados de comércio locais.
    *   **Quando usar:** Para coletar informações de estabelecimentos locais em pesquisas autorizadas.
    *   **Licença:** 🟢 **MIT**
*   **[FujiwaraChoki/MoneyPrinterV2](https://github.com/FujiwaraChoki/MoneyPrinterV2)**
    *   **O que é:** Geração autónoma de vídeos curtos em lote (TikTok/Shorts).
    *   **Quando usar:** Para automatizar a produção de vídeos curtos em lote.
    *   **Licença:** 🔴 **AGPL v3**.
*   **[harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo)**
    *   **O que é:** Ferramenta que gera vídeos curtos a partir de um tema ou palavra-chave usando modelos de IA.
    *   **Quando usar:** Para automatizar a criação de vídeos curtos com roteiro, narração e imagens.
    *   **Licença:** 🟢 **MIT**
*   **[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)**
    *   **O que é:** Web crawler otimizado para recolher conteúdo em Markdown para alimentar LLMs.
    *   **Quando usar:** Para extrair conteúdo de páginas em formato adequado a busca, RAG ou processamento por LLMs.
    *   **Licença:** 🔴 **AGPL v3** (Se vai colocar o Firecrawl no *backend* do seu micro-SaaS para raspar dados para o cliente final, e o sistema interagir via API pública exposta, corre riscos com a AGPL. Melhor usar a API oficial paga deles em produção).
*   **[browserbase/stagehand](https://github.com/browserbase/stagehand)**
    *   **O que é:** SDK TypeScript para automatizar a navegação e a interação com páginas web por meio de um navegador.
    *   **Quando usar:** Para construir automações e agentes que precisam interagir com sites em fluxos autorizados.
    *   **Licença:** 🟢 **MIT**.
*   **[tonhowtf/omniget](https://github.com/tonhowtf/omniget)**
    *   **O que é:** Uma aplicação de ambiente de trabalho de código aberto (disponível para Windows, macOS e Linux) que permite transferir cursos online (Udemy, Hotmart, Kiwify, etc.), vídeos, áudio e livros de mais de 1800 plataformas de forma nativa e sem a utilização da linha de comandos.
    *   **Quando usar:** Para arquivar localmente materiais de estudo e média para acesso offline, garantindo que os ficheiros permanecem no seu computador e podem ser reproduzidos diretamente na aplicação.
    *   **Licença:** 🟠 **GPL v3** (Perfeito para uso próprio, mas se modificar a aplicação para a distribuir, terá de fazê-lo sob a mesma licença aberta).
*   **[adrianhajdin/project_weather_app](https://github.com/adrianhajdin/project_weather_app)**
    *   **O que é:** Aplicação web de previsão do tempo construída como projeto demonstrativo.
    *   **Quando usar:** Para estudar integração de APIs de clima em uma interface web.
    *   **Licença:** Não identificada no repositório.
*   **[adrianhajdin/project_corona_tracker](https://github.com/adrianhajdin/project_corona_tracker)**
    *   **O que é:** Painel para acompanhar dados de casos de COVID-19; o título recebido na lista (“Quiz Game Multiplayer”) não corresponde ao conteúdo deste repositório.
    *   **Quando usar:** Como referência de visualização de dados consumidos de uma API.
    *   **Licença:** Não identificada no repositório.
*   **[keplergl/kepler.gl](https://github.com/keplergl/kepler.gl)**
    *   **O que é:** Aplicação web de código aberto para visualização geoespacial de grandes conjuntos de dados.
    *   **Quando usar:** Para explorar dados geográficos em mapas interativos.
    *   **Licença:** 🟢 **MIT**
*   **[adrianhajdin/project_cryptoverse](https://github.com/adrianhajdin/project_cryptoverse)**
    *   **O que é:** Dashboard demonstrativo com informações sobre criptomoedas.
    *   **Quando usar:** Para estudar interfaces que consomem dados de mercado e APIs de criptomoedas.
    *   **Licença:** Não identificada no repositório.
*   **[adrianhajdin/project_travel_advisor](https://github.com/adrianhajdin/project_travel_advisor)**
    *   **O que é:** Aplicação de descoberta de lugares e estabelecimentos para viagens.
    *   **Quando usar:** Para estudar mapas e busca de locais em uma aplicação React.
    *   **Licença:** 🟢 **MIT**
*   **[keen/keen-js](https://github.com/keen/keen-js)**
    *   **O que é:** SDKs JavaScript para enviar e consultar eventos no Keen, além de visualizações.
    *   **Quando usar:** Para integrar coleta e visualização de eventos em aplicações web.
    *   **Licença:** 🟢 **MIT**
*   **[apache/superset](https://github.com/apache/superset)**
    *   **O que é:** Plataforma de exploração de dados e criação de dashboards de business intelligence.
    *   **Quando usar:** Para consultar fontes de dados e compartilhar visualizações analíticas.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[iptv-org/iptv](https://github.com/iptv-org/iptv)**
    *   **O que é:** Coleção comunitária de listas de canais de televisão disponíveis publicamente.
    *   **Quando usar:** Para consultar listas IPTV organizadas por país e categoria.
    *   **Licença:** 🟢 **Unlicense** (dedicação ao domínio público).
*   **[lichess-org/lila](https://github.com/lichess-org/lila)**
    *   **O que é:** Código da plataforma de xadrez online Lichess.
    *   **Quando usar:** Para estudar ou hospedar uma plataforma de xadrez online.
    *   **Licença:** 🔴 **AGPL v3**
*   **[tldraw/tldraw](https://github.com/tldraw/tldraw)**
    *   **O que é:** SDK e ferramentas para criar experiências de quadro branco e desenho colaborativo.
    *   **Quando usar:** Para incorporar um canvas interativo em uma aplicação.
    *   **Licença:** Licença tldraw (source-available; consulte os termos do projeto).
*   **[flatlogic/sing-app-react](https://github.com/flatlogic/sing-app-react)**
    *   **O que é:** Template de dashboard administrativo em React.
    *   **Quando usar:** Para iniciar painéis de administração com componentes e páginas de exemplo.
    *   **Licença:** 🟢 **MIT**
*   **[img2threejs/img2threejs](https://github.com/img2threejs/img2threejs)**
    *   **O que é:** Ferramenta que reconstrói objetos de uma imagem como modelos 3D procedurais em Three.js.
    *   **Quando usar:** Para criar objetos animáveis a partir de referências visuais.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[storytold/artcraft](https://github.com/storytold/artcraft)**
    *   **O que é:** Ferramenta visual para criação de imagens e vídeos com IA, incluindo composição de cenas 2D e 3D.
    *   **Quando usar:** Para planejar cenas e controlar composição antes de gerar mídia.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft)**
    *   **O que é:** Skill para gerar vídeos promocionais editáveis a partir de sites usando Remotion.
    *   **Quando usar:** Para produzir vídeos de produto com cenas e animações programáticas.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[addsumtech/slides_maker](https://github.com/addsumtech/slides_maker)**
    *   **O que é:** Skill para criar apresentações PowerPoint editáveis a partir de documentos, código ou temas.
    *   **Quando usar:** Para gerar decks que possam ser revisados e editados no PowerPoint.
    *   **Licença:** 🟢 **MIT**
*   **[Zipstack/unstract](https://github.com/Zipstack/unstract)**
    *   **O que é:** Plataforma para extrair dados estruturados de documentos usando LLMs.
    *   **Quando usar:** Para criar fluxos de extração documental e expô-los como API ou ETL.
    *   **Licença:** 🔴 **AGPL v3**
*   **[metadimensions/morphic-ai](https://github.com/metadimensions/morphic-ai)**
    *   **O que é:** Protótipo open-source de mecanismo de busca com IA e interface generativa.
    *   **Quando usar:** Para estudar uma experiência de busca que apresenta respostas e componentes interativos.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[vaibhav-space/vindex](https://github.com/vaibhav-space/vindex)**
    *   **O que é:** Compilador de vídeo que gera dados estruturados e pesquisáveis para agentes e pipelines de IA.
    *   **Quando usar:** Para indexar vídeos e preparar transcrições, cenas e texto para busca ou RAG.
    *   **Licença:** 🟢 **MIT**
*   **[koshtaru/maestro](https://github.com/koshtaru/maestro)**
    *   **O que é:** Estúdio local de IA para criar imagens, música e vídeos a partir de prompts.
    *   **Quando usar:** Para experimentar geração de mídia com modelos executados localmente.
    *   **Licença:** 🟣 **WanGP Non-Commercial Evaluation License 1.1** (uso não comercial para avaliação).
*   **[JiaFeiMiao-K-Cat/DiscImageStudio](https://github.com/JiaFeiMiao-K-Cat/DiscImageStudio)**
    *   **O que é:** Aplicação multiplataforma para criar e gravar imagens visíveis na superfície de CDs, DVDs e Blu-ray.
    *   **Quando usar:** Para preparar imagens de disco e gravá-las em mídias ópticas compatíveis.
    *   **Licença:** 🟠 **GPL v3**
*   **[pear-devs/pear-desktop](https://github.com/pear-devs/pear-desktop)**
    *   **O que é:** Cliente desktop baseado em Electron para YouTube Music, com suporte a plugins e temas.
    *   **Quando usar:** Para usar uma interface desktop personalizável para YouTube Music.
    *   **Licença:** 🟢 **MIT**
*   **[VERT-sh/VERT](https://github.com/VERT-sh/VERT)**
    *   **O que é:** Conversor de arquivos com processamento local via WebAssembly e opção de self-hosting.
    *   **Quando usar:** Para converter imagens, áudio e documentos sem enviar os arquivos a um serviço remoto.
    *   **Licença:** 🔴 **AGPL v3**
*   **[felixrieseberg/windows95](https://github.com/felixrieseberg/windows95)**
    *   **O que é:** Emulador de Windows 95 empacotado como aplicação Electron multiplataforma.
    *   **Quando usar:** Para explorar um ambiente Windows 95 em caráter demonstrativo ou nostálgico.
    *   **Licença:** 🟢 **MIT**.
*   **[kando-menu/kando](https://github.com/kando-menu/kando)**
    *   **O que é:** Launcher de menus circulares acionados por atalhos e gestos.
    *   **Quando usar:** Para abrir rapidamente aplicativos e ações com menus radiais.
    *   **Licença:** 🟢 **MIT** para o código; documentação, configuração e recursos podem ter termos próprios.
*   **[puckeditor/puck](https://github.com/puckeditor/puck)**
    *   **O que é:** Editor visual de páginas para React, configurado com componentes personalizados.
    *   **Quando usar:** Para permitir que usuários montem páginas com blocos React da aplicação.
    *   **Licença:** 🟢 **MIT**
*   **[yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp)**
    *   **O que é:** Ferramenta de linha de comando para baixar áudio e vídeo de diversos sites.
    *   **Quando usar:** Para arquivar ou processar mídia que você tem autorização para baixar.
    *   **Licença:** 🟢 **Unlicense**
*   **[getmaxun/maxun](https://github.com/getmaxun/maxun)**
    *   **O que é:** Ferramenta para transformar páginas web em APIs estruturadas, com recursos de extração, automação, busca e monitoramento.
    *   **Quando usar:** Para coletar dados de sites e automatizar tarefas de navegador em fontes autorizadas.
    *   **Licença:** 🔴 **AGPL v3**.
*   **[unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)**
    *   **O que é:** Crawler open-source que extrai conteúdo web estruturado para aplicações de IA.
    *   **Quando usar:** Para preparar conteúdo de páginas para indexação, busca ou pipelines de RAG.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[browser-use/browser-use](https://github.com/browser-use/browser-use)**
    *   **O que é:** Biblioteca e infraestrutura de navegador para agentes de IA automatizarem interações web.
    *   **Quando usar:** Para executar fluxos de navegador em testes e tarefas web autorizadas.
    *   **Licença:** 🟢 **MIT**.
*   **[jo-inc/camofox-browser](https://github.com/jo-inc/camofox-browser)**
    *   **O que é:** Navegador headless para integrar navegação e automação web a agentes de IA.
    *   **Quando usar:** Para automatizar etapas de navegação por meio de um agente ou de uma aplicação baseada em navegador.
    *   **Licença:** 🟢 **MIT**.

---

## 🎨 Design e UI

*   **[shadcn-ui/ui](https://github.com/shadcn-ui/ui)**
    *   **O que é:** Coleção de componentes de interface acessíveis e personalizáveis para construir sistemas de UI.
    *   **Quando usar:** Para adicionar componentes ao projeto e adaptar o código ao seu design.
    *   **Licença:** 🟢 **MIT**.
*   **[google/material-design-icons](https://github.com/google/material-design-icons)**
    *   **O que é:** Repositório de ícones Material Design e Material Symbols do Google.
    *   **Quando usar:** Para criar interfaces com ícones consistentes e variantes de estilo.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[FortAwesome/Font-Awesome](https://github.com/FortAwesome/Font-Awesome)**
    *   **O que é:** Biblioteca de ícones e ferramentas do Font Awesome Free.
    *   **Quando usar:** Para inserir ícones em sites e aplicações web.
    *   **Licença:** Ícones **CC BY 4.0**, fontes **SIL OFL 1.1** e código **MIT**. A versão Pro tem termos próprios.
*   **[iconify/icon-sets (Streamline)](https://github.com/iconify/icon-sets/blob/master/json/streamline.json)**
    *   **O que é:** Coleção Streamline distribuída pelo Iconify. O arquivo reúne ícones em formato JSON.
    *   **Quando usar:** Para consumir ícones Streamline em projetos que usam o ecossistema Iconify.
    *   **Licença:** 🟢 **CC BY 4.0** para esta coleção, com atribuição.
*   **[VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)**
    *   **O que é:** Coleção de arquivos DESIGN.md com referências de sistemas visuais.
    *   **Quando usar:** Consultar diretrizes visuais para interfaces e agentes de design.
    *   **Licença:** 🟢 **MIT**.
*   **[remotion-dev/remotion](https://github.com/remotion-dev/remotion)**
    *   **O que é:** Framework React para criar vídeos programaticamente.
    *   **Quando usar:** Produzir vídeos e animações com componentes React.
    *   **Licença:** 🟣 **Remotion License (termos próprios para uso empresarial)**.
*   **[zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)**
    *   **O que é:** Ferramenta local de IA para recortar vídeos, com integração MCP.
    *   **Quando usar:** Preparar clipes a partir de vídeos longos.
    *   **Licença:** 🟢 **MIT**.
*   **[nexu-io/open-design](https://github.com/nexu-io/open-design)**
    *   **O que é:** Workspace de design colaborativo, local-first, com agente de IA para criar protótipos, animações, sites, aplicações, dashboards, apresentações, imagens e vídeos.
    *   **Quando usar:** Para criar e iterar artefactos de design com uma equipa e agentes de IA num ambiente local-first.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[danielgatis/rembg](https://github.com/danielgatis/rembg)**
    *   **O que é:** Removedor de fundo de imagem via IA.
    *   **Quando usar:** Para remover fundos de imagens em um fluxo de edição ou processamento em lote.
    *   **Licença:** 🟢 **MIT**
*   **[senlindesign/taste-skill](https://github.com/senlindesign/taste-skill)**
    *   **O que é:** Skill que analisa a linguagem visual de sites e extrai tokens de design e decisões de estilo.
    *   **Quando usar:** Para estudar o estilo de um site e transformar suas escolhas visuais em referências concretas.
    *   **Licença:** Não identificada no repositório.
*   **[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)**
    *   **O que é:** Alternativa ao Lucidchart que extrai o estilo CSS da marca.
    *   **Quando usar:** Para criar diagramas alinhados à identidade visual de uma marca usando o estilo extraído do site.
    *   **Licença:** 🟢 **MIT**
*   **[upscayl/upscayl](https://github.com/upscayl/upscayl)**
    *   **O que é:** Ampliação/Upscale de imagem na máquina local.
    *   **Quando usar:** Para ampliar imagens localmente sem enviá-las a um serviço na nuvem.
    *   **Licença:** 🔴 **AGPL v3** (Pode usar no seu PC livremente, mas não faça um "SaaS de Upscale" a cobrar sem abrir o código do SaaS).
*   **[xinntao/Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN)**
    *   **O que é:** Algoritmos de super-resolução e restauração de imagens e vídeos, com modelos para ampliar e reduzir ruído.
    *   **Quando usar:** Para restaurar ou ampliar imagens e vídeos com inferência local.
    *   **Licença:** 🟢 **BSD 3-Clause**
*   **[penpot/penpot](https://github.com/penpot/penpot)**
    *   **O que é:** Alternativa viável e livre ao Figma.
    *   **Quando usar:** Para desenhar interfaces, criar protótipos e colaborar em projetos de design.
    *   **Licença:** 🟡 **MPL 2.0** (Pode alojar no seu servidor de forma gratuita para a sua empresa usar sem restrições sobre os ficheiros criados).
*   **[meta/astryx](https://github.com/meta/astryx)**
    *   **O que é:** Sistema de design personalizável para React, com componentes acessíveis, temas e ferramentas para desenvolvedores e agentes de IA.
    *   **Quando usar:** Para construir interfaces React com componentes e temas prontos, mantendo a possibilidade de personalizar o estilo.
    *   **Licença:** 🟢 **MIT**
*   **[founded-labs/react-native-reusables](https://github.com/founded-labs/react-native-reusables)**
    *   **O que é:** Coleção de componentes personalizáveis que leva a abordagem do shadcn/ui ao React Native.
    *   **Quando usar:** Para montar interfaces de aplicativos React Native com componentes prontos e adaptáveis.
    *   **Licença:** 🟢 **MIT**
*   **[OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage)**
    *   **O que é:** Sistema de produção de vídeo assistida por agentes, com pipelines, ferramentas e skills para montar fluxos de criação audiovisual.
    *   **Quando usar:** Para automatizar etapas de produção e edição de vídeo com agentes de programação.
    *   **Licença:** 🔴 **AGPL v3**.
*   **[Remocn/remocn](https://github.com/Remocn/remocn)**
    *   **O que é:** Biblioteca de animações, transições, fundos e cenas pronta para projetos Remotion.
    *   **Quando usar:** Para montar vídeos programáticos com componentes visuais reutilizáveis.
    *   **Licença:** 🟢 **MIT**.
*   **[arvindrk/extract-design-system](https://github.com/arvindrk/extract-design-system)**
    *   **O que é:** Skill e CLI que extraem tokens de cor, tipografia, espaçamento e sombras de sites públicos.
    *   **Quando usar:** Para obter uma referência de design system e tokens CSS a partir de um site.
    *   **Licença:** 🟢 **MIT**.
*   **[Devesh-Shirsath/spotkit](https://github.com/Devesh-Shirsath/spotkit)**
    *   **O que é:** Skill que gera ilustrações SVG minimalistas e coerentes para interfaces de produto.
    *   **Quando usar:** Para criar ilustrações abstratas para recursos, estados vazios e telas de produto.
    *   **Licença:** 🟢 **MIT**.
*   **[kubai087/kubai-icons](https://github.com/kubai087/kubai-icons)**
    *   **O que é:** Skill para criar ícones animados em SVG e coleção de ícones para frameworks web e SwiftUI.
    *   **Quando usar:** Para desenhar ícones próprios ou integrar uma coleção de ícones a uma aplicação.
    *   **Licença:** A skill tem licença própria source-available; os ícones e pacotes são **MIT**; o site tem direitos reservados. Consulte `LICENSING.md`.
*   **[BoardUI/boardui](https://github.com/BoardUI/boardui)**
    *   **O que é:** Design system React para interfaces de agentes, com componentes e uma aplicação de chat de exemplo.
    *   **Quando usar:** Para criar interfaces web de chat e produtos com agentes de IA.
    *   **Licença:** 🟢 **MIT**.
*   **[joshpuckett/allo](https://github.com/joshpuckett/allo)**
    *   **O que é:** Família tipográfica open-source chamada Allo.
    *   **Quando usar:** Para escolher e testar uma fonte em interfaces ou materiais gráficos.
    *   **Licença:** 🟢 **SIL Open Font License 1.1**.
*   **[theatre-js/theatre](https://github.com/theatre-js/theatre)**
    *   **O que é:** Editor de motion design para criar e controlar animações em projetos web.
    *   **Quando usar:** Para compor animações interativas e ajustar timelines diretamente em aplicações web.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[svgdotjs/svg.js](https://github.com/svgdotjs/svg.js)**
    *   **O que é:** Biblioteca JavaScript leve para criar, manipular e animar elementos SVG.
    *   **Quando usar:** Para gerar ou controlar gráficos vetoriais em interfaces web.
    *   **Licença:** 🟢 **MIT**.

---

## 🎮 Jogos, 3D e Computação Gráfica

Ferramentas para criar ativos 3D, integrar agentes a ferramentas de modelagem e engines de jogos, e desenvolver sistemas gráficos.

*   **[ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender)**
    *   **O que é:** Complemento e servidor MCP comunitário que permite a modelos de linguagem controlar o Blender para criar e manipular cenas 3D.
    *   **Quando usar:** Para modelar ou editar cenas do Blender com um agente conectado por MCP.
    *   **Licença:** 🟠 **GPL 3.0**.
*   **[shefq/blendrelay-mcp](https://github.com/shefq/blendrelay-mcp)**
    *   **O que é:** Add-on para Blender 4.5+ e servidor MCP para criar e editar cenas, trabalhar com referências e direcionar alterações a partir do viewport.
    *   **Quando usar:** Para transformar instruções e referências visuais em alterações na cena aberta do Blender por meio de um agente compatível.
    *   **Licença:** 🟢 **MIT**.
*   **[OpenDCAI/GameFactory-3A](https://github.com/OpenDCAI/GameFactory-3A)**
    *   **O que é:** Framework e conjunto de skills para geração de jogos e ativos, com suporte a fluxos que envolvem Unreal Engine, Blender, Unity, Godot e Three.js.
    *   **Quando usar:** Para explorar a criação de jogos assistida por IA e integrar ativos de imagem, 3D, movimento e áudio.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[IvanMurzak/Unity-MCP](https://github.com/IvanMurzak/Unity-MCP)**
    *   **O que é:** Skills, ferramentas MCP e CLI que conectam agentes de IA ao Unity Editor e ao jogo em execução.
    *   **Quando usar:** Para automatizar criação, inspeção e testes em projetos Unity com um agente.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[hi-godot/godot-ai](https://github.com/hi-godot/godot-ai)**
    *   **O que é:** Servidor MCP e ferramentas que conectam agentes de IA ao editor Godot em execução para operar cenas, nós, scripts e recursos do projeto.
    *   **Quando usar:** Para inspecionar e alterar projetos Godot por meio de clientes compatíveis com MCP.
    *   **Licença:** 🟢 **MIT**.
*   **[chongdashu/unreal-mcp](https://github.com/chongdashu/unreal-mcp)**
    *   **O que é:** Servidor MCP experimental para controlar o Unreal Engine a partir de clientes de agentes de IA.
    *   **Quando usar:** Para automatizar consultas e ações em projetos Unreal Engine 5.5+ por linguagem natural.
    *   **Licença:** 🟢 **MIT** indicada no README; não há arquivo LICENSE na raiz do repositório.
*   **[microsoft/TRELLIS.2](https://github.com/microsoft/TRELLIS.2)**
    *   **O que é:** Modelo de geração imagem-para-3D que cria ativos detalhados, com topologia complexa e materiais PBR.
    *   **Quando usar:** Para gerar modelos 3D texturizados a partir de imagens de referência.
    *   **Licença:** 🟢 **MIT**.
*   **[Tencent-Hunyuan/Hunyuan3D-2](https://github.com/Tencent-Hunyuan/Hunyuan3D-2)**
    *   **O que é:** Modelos de difusão da Tencent para gerar formas e texturas de ativos 3D a partir de texto ou imagens.
    *   **Quando usar:** Para prototipar modelos 3D a partir de prompts e imagens de referência.
    *   **Licença:** 🟣 **Tencent Hunyuan 3D 2.0 Community License**; consulte as restrições de uso e território no arquivo LICENSE.
*   **[VAST-AI-Research/TripoSR](https://github.com/VAST-AI-Research/TripoSR)**
    *   **O que é:** Modelo de reconstrução rápida de objetos 3D a partir de uma única imagem.
    *   **Quando usar:** Para gerar uma malha 3D inicial de um objeto a partir de uma imagem.
    *   **Licença:** 🟢 **MIT**.
*   **[VAST-AI-Research/ShaderAgent](https://github.com/VAST-AI-Research/ShaderAgent)**
    *   **O que é:** Agente de geração de materiais procedurais que cria shaders editáveis e refina os resultados por avaliação iterativa.
    *   **Quando usar:** Para gerar e ajustar materiais procedurais em fluxos de computação gráfica.
    *   **Licença:** 🟢 **MIT** para o código; os arquivos `.blend` de exemplo usam **CC BY-NC-SA 3.0**.
*   **[nerfstudio-project/nerfstudio](https://github.com/nerfstudio-project/nerfstudio)**
    *   **O que é:** Framework colaborativo para criar, treinar e visualizar NeRFs e reconstruções de cenas 3D.
    *   **Quando usar:** Para reconstruir ou sintetizar cenas 3D a partir de imagens e vídeos.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[TokisanGames/Terrain3D](https://github.com/TokisanGames/Terrain3D)**
    *   **O que é:** Sistema de terreno editável e de alto desempenho para Godot 4, distribuído como GDExtension.
    *   **Quando usar:** Para criar paisagens com escultura, pintura de texturas e importação de mapas de altura.
    *   **Licença:** 🟢 **MIT**.
*   **[jrouwe/JoltPhysics](https://github.com/jrouwe/JoltPhysics)**
    *   **O que é:** Biblioteca C++ multi-core de física de corpos rígidos e detecção de colisões.
    *   **Quando usar:** Para adicionar simulação de física a jogos e aplicações de realidade virtual.
    *   **Licença:** 🟢 **MIT**.
*   **[guillaumeblanc/ozz-animation](https://github.com/guillaumeblanc/ozz-animation)**
    *   **O que é:** Biblioteca C++ e conjunto de ferramentas para reprodução e processamento de animações esqueléticas.
    *   **Quando usar:** Para integrar animações de personagens em engines e aplicações 3D.
    *   **Licença:** 🟢 **MIT**.
*   **[recastnavigation/recastnavigation](https://github.com/recastnavigation/recastnavigation)**
    *   **O que é:** Conjunto de ferramentas para gerar malhas de navegação (*navmeshes*) e calcular rotas em jogos.
    *   **Quando usar:** Para criar navegação de personagens e agentes dentro de níveis 3D.
    *   **Licença:** 🟢 **zlib**.
*   **[zeux/meshoptimizer](https://github.com/zeux/meshoptimizer)**
    *   **O que é:** Biblioteca C/C++ com algoritmos para otimizar, simplificar e comprimir malhas 3D.
    *   **Quando usar:** Para reduzir o tamanho de modelos e melhorar a eficiência de renderização em GPU.
    *   **Licença:** 🟢 **MIT**.
*   **[fengyiqicoder/awesome-fable-5.2](https://github.com/fengyiqicoder/awesome-fable-5.2)**
    *   **O que é:** Galeria curada de jogos, mundos 3D e páginas interativas criados com Claude Fable 5.2.
    *   **Quando usar:** Para explorar exemplos e demonstrações de projetos gerados por IA.
    *   **Licença:** 🟢 **CC0**.
*   **[cranebeaker/coop-anything](https://github.com/cranebeaker/coop-anything)**
    *   **O que é:** Servidor MCP e playbook para adaptar jogos originalmente single-player a partidas cooperativas online ou em tela dividida.
    *   **Quando usar:** Para experimentar uma adaptação cooperativa de um jogo com apoio de um agente.
    *   **Licença:** 🟢 **MIT**.
*   **[erkamyaman/rea-games](https://github.com/erkamyaman/rea-games)**
    *   **O que é:** Framework aberto para analisar um jogo, reconstruí-lo em outra engine e comparar o comportamento quadro a quadro.
    *   **Quando usar:** Para documentar e reproduzir mecanicamente jogos em web, Rust ou Godot.
    *   **Licença:** 🟢 **MIT**.
*   **[nexu-io/opengame](https://github.com/nexu-io/opengame)**
    *   **O que é:** Plataforma de desenvolvimento de jogos com IA para Unity e Unreal, com exemplos remixáveis e publicação para várias plataformas.
    *   **Quando usar:** Para prototipar jogos e experiências 3D com agentes de programação.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[shinyobjectz/raea](https://github.com/shinyobjectz/raea)**
    *   **O que é:** Engine de renderização em Rust e Bevy para criar vídeos, motion graphics, cenas 3D e jogos usando React e TypeScript.
    *   **Quando usar:** Para renderizar composições e animações localmente com aceleração por GPU.
    *   **Licença:** 🟣 **FSL 1.1 (ALv2 Future License)**; restringe usos que concorram com o software.
*   **[opentoonz/opentoonz](https://github.com/opentoonz/opentoonz)**
    *   **O que é:** Software completo de animação 2D, usado para criar desenhos e sequências animadas.
    *   **Quando usar:** Para produzir animações 2D quadro a quadro em um aplicativo desktop.
    *   **Licença:** 🟢 **BSD 3-Clause** para o projeto; componentes de terceiros podem ter licenças próprias.
*   **[friction2d/friction](https://github.com/friction2d/friction)**
    *   **O que é:** Aplicativo de gráficos vetoriais e motion design 2D.
    *   **Quando usar:** Para criar e animar composições vetoriais em um editor visual.
    *   **Licença:** 🟠 **GPL v3**.
*   **[freemocap/freemocap](https://github.com/freemocap/freemocap)**
    *   **O que é:** Sistema de captura de movimento sem marcadores que usa câmeras comuns para estimar movimentos corporais em 3D.
    *   **Quando usar:** Para registrar movimento e gerar dados de animação sem equipamentos dedicados de mocap.
    *   **Licença:** 🔴 **AGPL v3**.
*   **[synfig/synfig](https://github.com/synfig/synfig)**
    *   **O que é:** Software open-source para criar animações vetoriais 2D.
    *   **Quando usar:** Para produzir animações 2D com interpolação e edição em timeline.
    *   **Licença:** 🟠 **GPL v3**.
*   **[effekseer/Effekseer](https://github.com/effekseer/Effekseer)**
    *   **O que é:** Ferramenta de autoria e runtime para criar efeitos visuais em tempo real.
    *   **Quando usar:** Para desenvolver efeitos de partículas e animações visuais para jogos e aplicações.
    *   **Licença:** 🟢 **MIT**.
*   **[pencil2d/pencil](https://github.com/pencil2d/pencil)**
    *   **O que é:** Aplicativo multiplataforma para desenhar animações 2D à mão.
    *   **Quando usar:** Para criar animações quadro a quadro em bitmap e vetor com um fluxo simples.
    *   **Licença:** 🟠 **GPL v2**.
*   **[AcademySoftwareFoundation/openvdb](https://github.com/AcademySoftwareFoundation/openvdb)**
    *   **O que é:** Biblioteca e ferramentas para representar e manipular dados volumétricos esparsos em 3D.
    *   **Quando usar:** Para trabalhar com volumes, efeitos e simulações em pipelines de computação gráfica.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[NatronGitHub/Natron](https://github.com/NatronGitHub/Natron)**
    *   **O que é:** Aplicativo open-source de composição de vídeo baseado em nós, voltado a efeitos visuais.
    *   **Quando usar:** Para compor imagens, aplicar efeitos e montar pipelines de pós-produção audiovisual.
    *   **Licença:** 🟠 **GPL v2**.

---

## 🧱 CAD, Modelagem Paramétrica & Automação

Aplicações e bibliotecas para projetar modelos CAD, definir peças por código ou conectar agentes a ferramentas de modelagem.

*   **[tangency-labs/solidcraft](https://github.com/tangency-labs/solidcraft)**
    *   **O que é:** Aplicação CAD paramétrica open-source, escrita em Rust, com versões desktop, web e automação por MCP.
    *   **Quando usar:** Para modelar peças paramétricas e automatizar operações CAD com agentes.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[tangency-labs/solidcore](https://github.com/tangency-labs/solidcore)**
    *   **O que é:** Núcleo geométrico B-rep em Rust, compatível com WebAssembly e focado em operações CAD determinísticas.
    *   **Quando usar:** Para criar aplicações CAD ou ferramentas de geometria que precisem de um kernel B-rep.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[build123d/build123d](https://github.com/build123d/build123d)**
    *   **O que é:** Biblioteca Python para modelagem CAD paramétrica baseada no Open CASCADE Technology.
    *   **Quando usar:** Para descrever peças e montagens 3D por código Python.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[CadQuery/cadquery](https://github.com/CadQuery/cadquery)**
    *   **O que é:** Framework Python para modelagem CAD paramétrica usando scripts.
    *   **Quando usar:** Para gerar e ajustar modelos CAD reproduzíveis a partir de código.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[openscad/openscad](https://github.com/openscad/openscad)**
    *   **O que é:** Software CAD programático que define modelos 3D por meio de código declarativo.
    *   **Quando usar:** Para criar peças paramétricas que possam ser versionadas e modificadas como código.
    *   **Licença:** 🟠 **GPL v2**, com exceção para ligação à biblioteca CGAL conforme o arquivo COPYING.
*   **[FreeCAD/FreeCAD](https://github.com/FreeCAD/FreeCAD)**
    *   **O que é:** Aplicação multiplataforma de modelagem 3D paramétrica e CAD.
    *   **Quando usar:** Para criar ou editar peças e montagens em um ambiente CAD de desktop.
    *   **Licença:** 🟠 **LGPL 2.1**.
*   **[neka-nat/freecad-mcp](https://github.com/neka-nat/freecad-mcp)**
    *   **O que é:** Servidor MCP para conectar agentes de IA ao FreeCAD.
    *   **Quando usar:** Para automatizar tarefas de modelagem no FreeCAD por meio de um cliente compatível com MCP.
    *   **Licença:** 🟢 **MIT**.
*   **[KittyCAD/modeling-app](https://github.com/KittyCAD/modeling-app)**
    *   **O que é:** Aplicação Zoo Design Studio da KittyCAD para modelagem CAD.
    *   **Quando usar:** Para explorar um fluxo de modelagem CAD integrado ao ecossistema KittyCAD.
    *   **Licença:** 🟢 **MIT**.
*   **[wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)**
    *   **O que é:** Engine de modelagem 3D em Rust para agentes, com modelagem B-rep, CLI e servidores MCP.
    *   **Quando usar:** Para automatizar modelagem geométrica por comandos ou por um agente conectado via MCP.
    *   **Licença:** 🟠 **GPL v3**.

---

## 🏠 Self-Hosted, Privacidade & Casa Inteligente

A esmagadora maioria destes projetos utiliza a GPL/AGPL para garantir que contribuidores comunitários protegem o código. Pode usar, quebrar e refazer no servidor da sua casa à vontade sem stress. Só não os empacote para venda.

*   **[paperless-ngx/paperless-ngx](https://github.com/paperless-ngx/paperless-ngx)**
    *   **O que é:** Gestor de PDFs OCR e notas fiscais locais.
    *   **Quando usar:** Para digitalizar, organizar e pesquisar documentos em uma instalação própria.
    *   **Licença:** 🟠 **GPL v3**
*   **[karakeep-app/karakeep](https://github.com/karakeep-app/karakeep)**
    *   **O que é:** Guardar links/vídeos (*Bookmark everything*).
    *   **Quando usar:** Para salvar e consultar links e vídeos em uma biblioteca pessoal auto-hospedada.
    *   **Licença:** 🔴 **AGPL v3**
*   **[dani-garcia/vaultwarden](https://github.com/dani-garcia/vaultwarden)**
    *   **O que é:** Gestor de senhas super-leve (API Bitwarden).
    *   **Quando usar:** Para hospedar um servidor leve compatível com clientes Bitwarden.
    *   **Licença:** 🔴 **AGPL v3** por padrão; o diretório `bitwarden_license/` usa Bitwarden License v1.
*   **[anyproto/anytype-ts](https://github.com/anyproto/anytype-ts)**
    *   **O que é:** Alternativa focada em privacidade ao Notion.
    *   **Quando usar:** Para organizar conhecimento e documentos em um espaço de trabalho com foco em privacidade.
    *   **Licença:** 🟣 **Any Source Available License** (Livre para uso próprio, restrita para SaaS de terceiros).
*   **[AdguardTeam/AdGuardHome](https://github.com/AdguardTeam/AdGuardHome)**
    *   **O que é:** DNS e bloqueador de publicidade à escala da rede local.
    *   **Quando usar:** Para filtrar anúncios e domínios indesejados para os dispositivos de uma rede doméstica.
    *   **Licença:** 🟠 **GPL v3**
*   **[syncthing/syncthing](https://github.com/syncthing/syncthing)**
    *   **O que é:** Sincronização de ficheiros P2P (estilo DropBox).
    *   **Quando usar:** Para manter pastas sincronizadas entre dispositivos sem depender de um serviço centralizado de armazenamento.
    *   **Licença:** 🟡 **MPL 2.0**
*   **[home-assistant/core](https://github.com/home-assistant/core)**
    *   **O que é:** O cérebro central para toda a domótica e dispositivos da sua casa.
    *   **Quando usar:** Para conectar e automatizar dispositivos inteligentes em uma instalação própria.
    *   **Licença:** 🟢 **Apache 2.0** (Muito generosa para a comunidade e fabricantes terceiros).
*   **[advplyr/audiobookshelf](https://github.com/advplyr/audiobookshelf)**
    *   **O que é:** Servidor *self-hosted* focado em Audiobooks e Podcasts.
    *   **Quando usar:** Para organizar e transmitir uma biblioteca pessoal de audiolivros e podcasts.
    *   **Licença:** 🟠 **GPL v3**
*   **[Stirling-Tools/Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF)**
    *   **O que é:** Ferramenta canivete-suíço para manipular PDFs sem depender da Cloud.
    *   **Quando usar:** Para realizar operações comuns em PDFs mantendo os arquivos em uma instância própria.
    *   **Licença:** 🟠 **GPL v3**
*   **[we-promise/sure](https://github.com/we-promise/sure)**
    *   **O que é:** Aplicação de finanças pessoais que pode ser auto-hospedada; é um fork comunitário do projeto Maybe Finance.
    *   **Quando usar:** Para gerir orçamento, patrimônio e gastos em uma instância própria, acessível pelo navegador e por aplicativos clientes.
    *   **Licença:** 🔴 **AGPL v3**
*   **[mbillow/localthings](https://github.com/mbillow/localthings)**
    *   **O que é:** Integração do Home Assistant com eletrodomésticos Samsung pela rede local, sem exigir uma conta na nuvem.
    *   **Quando usar:** Para controlar aparelhos Samsung compatíveis com SmartThings dentro de uma configuração local de casa inteligente.
    *   **Licença:** 🟢 **MIT**
*   **[RandomNinjaAtk/arr-scripts](https://github.com/RandomNinjaAtk/arr-scripts)**
    *   **O que é:** Scripts de automação para containers LinuxServer.io de ferramentas como Sonarr, Radarr e Lidarr.
    *   **Quando usar:** Para automatizar tarefas de manutenção e configuração em um servidor de mídia self-hosted.
    *   **Licença:** 🔴 **GPL v3**
*   **[plausible/community-edition](https://github.com/plausible/community-edition)**
    *   **O que é:** Exemplo de configuração Docker Compose para hospedar a edição comunitária do Plausible Analytics.
    *   **Quando usar:** Para consultar a implantação auto-hospedada do Plausible; este repositório reúne a configuração de implantação.
    *   **Licença:** 🟢 **MIT**
*   **[AppFlowy-IO/AppFlowy](https://github.com/AppFlowy-IO/AppFlowy)**
    *   **O que é:** Workspace colaborativo open-source para projetos, wikis e documentos, com foco em controle dos dados.
    *   **Quando usar:** Como alternativa auto-hospedável ao Notion para organizar conhecimento e trabalho em equipe.
    *   **Licença:** 🔴 **AGPL v3**
*   **[open-webui/open-webui](https://github.com/open-webui/open-webui)**
    *   **O que é:** Interface self-hosted para conversar com modelos locais via Ollama e modelos compatíveis com a API da OpenAI.
    *   **Quando usar:** Para disponibilizar uma interface de chat local ou privada para modelos de linguagem.
    *   **Licença:** 🟣 **Open WebUI License**; a licença exige preservar a marca Open WebUI nas distribuições e implantações.
*   **[cjpais/Handy](https://github.com/cjpais/Handy)**
    *   **O que é:** Aplicação extensível de transcrição de fala para texto que funciona offline.
    *   **Quando usar:** Para ditar ou transcrever áudio localmente sem enviar gravações a um serviço remoto.
    *   **Licença:** 🟢 **MIT**.
*   **[Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv)**
    *   **O que é:** Ferramenta para remover aplicativos e componentes indesejados de Android TV e Google TV pela rede local.
    *   **Quando usar:** Para configurar uma TV compatível e reduzir aplicativos pré-instalados, conferindo cada remoção antes de aplicá-la.
    *   **Licença:** 🟢 **MIT**.
*   **[ersinkoc/phonebox](https://github.com/ersinkoc/phonebox)**
    *   **O que é:** Aplicativo que transforma um celular Android antigo em painel de mesa e controle para computadores.
    *   **Quando usar:** Para exibir widgets e controles de sistema, mídia e automação usando conexão USB ou Wi-Fi local.
    *   **Licença:** 🟢 **MIT**.
*   **[thtbee/nectarlink](https://github.com/thtbee/nectarlink)**
    *   **O que é:** Aplicativo local-first que conecta celulares Android a computadores com comunicação criptografada de ponta a ponta.
    *   **Quando usar:** Para compartilhar recursos entre celular e desktop sem conta ou serviço de nuvem.
    *   **Licença:** Licenças mistas: **GPL 3.0-or-later** para o aplicativo, **MPL 2.0** para bibliotecas centrais e **CC BY 4.0** para a documentação; consulte `LICENSE` e `LICENSES/`.

---

## 🔐 Segurança, Pentest & OSINT

*   **[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)**
    *   **O que é:** Coleção de skills de segurança para revisão de aplicações por agentes.
    *   **Quando usar:** Apoiar avaliações de segurança autorizadas.
    *   **Licença:** 🟢 **MIT**.
*   **[Infisical/infisical](https://github.com/Infisical/infisical)**
    *   **O que é:** Plataforma de gestão de segredos, certificados e acesso a credenciais.
    *   **Quando usar:** Centralizar segredos de aplicações e ambientes.
    *   **Licença:** 🟣 **MIT no código principal; diretório ee/ sob licença empresarial**.
*   **[OWASP/CheatSheetSeries](https://github.com/OWASP/CheatSheetSeries)**
    *   **O que é:** Guias concisos de boas práticas para segurança de aplicações.
    *   **Quando usar:** Para consultar recomendações durante o desenvolvimento e revisão de sistemas.
    *   **Licença:** CC-BY-SA 4.0
*   **[semgrep/semgrep](https://github.com/semgrep/semgrep)**
    *   **O que é:** Ferramenta de análise estática que procura padrões de bugs e vulnerabilidades no código-fonte.
    *   **Quando usar:** Para incluir verificações SAST em revisões de código ou pipelines de CI.
    *   **Licença:** 🟠 **LGPL 2.1**
*   **[google/osv-scanner](https://github.com/google/osv-scanner)**
    *   **O que é:** Scanner de vulnerabilidades de dependências que consulta os dados do OSV.
    *   **Quando usar:** Para verificar dependências e arquivos de lock em busca de vulnerabilidades conhecidas.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[zizmorcore/zizmor](https://github.com/zizmorcore/zizmor)**
    *   **O que é:** Analisador estático de segurança para CI/CD, incluindo workflows do GitHub Actions.
    *   **Quando usar:** Para detectar riscos de segurança em workflows antes de integrá-los ou executá-los.
    *   **Licença:** 🟢 **MIT**
*   **[bridgecrewio/checkov](https://github.com/bridgecrewio/checkov)**
    *   **O que é:** Scanner de infraestrutura como código, imagens de contêiner e pacotes para encontrar configurações inseguras e vulnerabilidades.
    *   **Quando usar:** Para revisar Terraform, Kubernetes e outras configurações antes da implantação.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[anchore/grype](https://github.com/anchore/grype)**
    *   **O que é:** Scanner de vulnerabilidades para imagens de contêiner e sistemas de arquivos.
    *   **Quando usar:** Para localizar vulnerabilidades conhecidas em imagens e arquivos antes de distribuir ou implantar.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[danielmiessler/SecLists](https://github.com/danielmiessler/SecLists)**
    *   **O que é:** Coleção de listas de nomes, URLs, senhas e payloads usada em testes de segurança.
    *   **Quando usar:** Em avaliações autorizadas de aplicações e infraestrutura.
    *   **Licença:** 🟢 **MIT**
*   **[swisskyrepo/PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)**
    *   **O que é:** Coleção de payloads e técnicas de teste para segurança de aplicações web.
    *   **Quando usar:** Como referência em pentests e laboratórios autorizados.
    *   **Licença:** 🟢 **MIT**
*   **[Findomain/Findomain](https://github.com/Findomain/Findomain)**
    *   **O que é:** Ferramenta de descoberta e monitoramento de subdomínios.
    *   **Quando usar:** Para mapear a superfície externa de domínios sob avaliação autorizada.
    *   **Licença:** 🟠 **GPL v3**
*   **[tomnomnom/assetfinder](https://github.com/tomnomnom/assetfinder)**
    *   **O que é:** Ferramenta de linha de comando para descobrir domínios relacionados.
    *   **Quando usar:** Para reconhecimento de domínios em auditorias autorizadas.
    *   **Licença:** 🟢 **MIT**
*   **[projectdiscovery/naabu](https://github.com/projectdiscovery/naabu)**
    *   **O que é:** Scanner de portas escrito em Go.
    *   **Quando usar:** Para inventariar serviços expostos em ambientes autorizados.
    *   **Licença:** 🟢 **MIT**
*   **[ffuf/ffuf](https://github.com/ffuf/ffuf)**
    *   **O que é:** Fuzzer web rápido para descoberta de conteúdo e parâmetros.
    *   **Quando usar:** Em testes autorizados de aplicações web.
    *   **Licença:** 🟢 **MIT**
*   **[OJ/gobuster](https://github.com/OJ/gobuster)**
    *   **O que é:** Ferramenta para descoberta de diretórios, arquivos, DNS e hosts virtuais.
    *   **Quando usar:** Para reconhecimento autorizado de aplicações e domínios.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[sqlmapproject/sqlmap](https://github.com/sqlmapproject/sqlmap)**
    *   **O que é:** Ferramenta de testes automatizados de injeção SQL.
    *   **Quando usar:** Para avaliar aplicações próprias ou com autorização explícita.
    *   **Licença:** Não identificada pelo GitHub nesta revisão.
*   **[rapid7/metasploit-framework](https://github.com/rapid7/metasploit-framework)**
    *   **O que é:** Framework para desenvolvimento e execução de testes de exploração de vulnerabilidades.
    *   **Quando usar:** Em laboratórios e avaliações de segurança autorizadas.
    *   **Licença:** Consulte as licenças publicadas pelo projeto.
*   **[nmap/nmap](https://github.com/nmap/nmap)**
    *   **O que é:** Scanner de rede para descoberta de hosts e serviços.
    *   **Quando usar:** Para inventariar redes próprias ou autorizadas.
    *   **Licença:** Consulte a licença publicada no repositório.
*   **[projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei)**
    *   **O que é:** Scanner de vulnerabilidades baseado em templates configuráveis.
    *   **Quando usar:** Para verificar aplicações, APIs e infraestrutura sob sua responsabilidade.
    *   **Licença:** 🟢 **MIT**
*   **[hashcat/hashcat](https://github.com/hashcat/hashcat)**
    *   **O que é:** Ferramenta de recuperação e auditoria de senhas.
    *   **Quando usar:** Para testar a robustez de hashes e credenciais próprias ou autorizadas.
    *   **Licença:** Não identificada pelo GitHub nesta revisão.
*   **[sherlock-project/sherlock](https://github.com/sherlock-project/sherlock)**
    *   **O que é:** Ferramenta para buscar nomes de usuário em redes sociais e sites.
    *   **Quando usar:** Para pesquisas OSINT dentro dos limites de privacidade e autorização aplicáveis.
    *   **Licença:** 🟢 **MIT**
*   **[twintproject/twint](https://github.com/twintproject/twint)**
    *   **O que é:** Ferramenta Python para coleta de dados públicos do Twitter/X.
    *   **Quando usar:** Para estudos e análises que respeitem os termos e regras da plataforma.
    *   **Licença:** 🟢 **MIT**
    *   **Status:** Arquivado no GitHub; a integração com Twitter/X pode estar desatualizada.
*   **[laramies/theHarvester](https://github.com/laramies/theHarvester)**
    *   **O que é:** Ferramenta OSINT para coletar e-mails, nomes, subdomínios e hosts.
    *   **Quando usar:** Para reconhecimento de fontes públicas em auditorias autorizadas.
    *   **Licença:** 🟠 **GPL v2**
*   **[NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra)**
    *   **O que é:** Framework de engenharia reversa de software.
    *   **Quando usar:** Para analisar binários e entender o funcionamento de programas.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[skylot/jadx](https://github.com/skylot/jadx)**
    *   **O que é:** Descompilador de bytecode Android para código Java legível.
    *   **Quando usar:** Para inspecionar aplicações Android em análises autorizadas.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[frida/frida](https://github.com/frida/frida)**
    *   **O que é:** Toolkit para instrumentar aplicações em execução e inspecionar seu comportamento.
    *   **Quando usar:** Em depuração, pesquisa e testes de segurança autorizados.
    *   **Licença:** Consulte as licenças publicadas pelo projeto.
*   **[rizinorg/rizin](https://github.com/rizinorg/rizin)**
    *   **O que é:** Framework e conjunto de ferramentas para engenharia reversa.
    *   **Quando usar:** Para analisar binários e depurar programas.
    *   **Licença:** 🟠 **LGPL v3**
*   **[aircrack-ng/aircrack-ng](https://github.com/aircrack-ng/aircrack-ng)**
    *   **O que é:** Conjunto de ferramentas de auditoria de redes Wi-Fi.
    *   **Quando usar:** Para avaliar a segurança de redes próprias ou autorizadas.
    *   **Licença:** 🟠 **GPL v2**
*   **[wifiphisher/wifiphisher](https://github.com/wifiphisher/wifiphisher)**
    *   **O que é:** Framework para simulações de pontos de acesso e campanhas de phishing em Wi-Fi.
    *   **Quando usar:** Somente em exercícios de conscientização e testes explicitamente autorizados.
    *   **Licença:** 🟠 **GPL v3**
*   **[PowerShellMafia/PowerSploit](https://github.com/PowerShellMafia/PowerSploit)**
    *   **O que é:** Coleção de módulos PowerShell para testes de segurança e pós-exploração.
    *   **Quando usar:** Em laboratórios controlados e auditorias autorizadas.
    *   **Licença:** Não identificada pelo GitHub nesta revisão.
    *   **Status:** Arquivado no GitHub.
*   **[SpecterOps/BloodHound](https://github.com/SpecterOps/BloodHound)**
    *   **O que é:** Ferramenta para visualizar relações e caminhos de privilégio em ambientes de identidade.
    *   **Quando usar:** Para auditoria autorizada de Active Directory e Entra ID.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[Velocidex/velociraptor](https://github.com/Velocidex/velociraptor)**
    *   **O que é:** Plataforma de coleta e análise forense digital em endpoints.
    *   **Quando usar:** Para investigação e resposta a incidentes em dispositivos sob sua gestão.
    *   **Licença:** Consulte as licenças publicadas pelo projeto.
*   **[openai/codex-security](https://github.com/openai/codex-security)**
    *   **O que é:** CLI e SDK TypeScript para encontrar, investigar, validar e corrigir vulnerabilidades em código.
    *   **Quando usar:** Para automatizar análises de segurança em repositórios, alterações Git ou pipelines de CI.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[NousResearch/hermes-official-plugins (hermes-security)](https://github.com/NousResearch/hermes-official-plugins/tree/main/hermes-security)**
    *   **O que é:** Plugin oficial do Hermes Agent que analisa um repositório em busca de vulnerabilidades e documenta evidências e cobertura.
    *   **Quando usar:** Para revisar código com modos de análise padrão, aprofundado ou focado em diferenças.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[NVIDIA/garak](https://github.com/NVIDIA/garak)**
    *   **O que é:** Scanner de vulnerabilidades para modelos de linguagem e aplicações baseadas em LLMs, com sondas para falhas como injeção de prompt, vazamento de dados e jailbreaks.
    *   **Quando usar:** Para executar avaliações de red team em modelos e aplicações de IA generativa sob autorização.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[microsoft/PyRIT](https://github.com/microsoft/PyRIT)**
    *   **O que é:** Toolkit Python da Microsoft para identificar riscos de segurança e proteção em sistemas de IA generativa por testes automatizados, adaptativos e conduzidos por pessoas.
    *   **Quando usar:** Para estruturar exercícios de red team e testar modelos ou aplicações de IA generativa.
    *   **Licença:** 🟢 **MIT**.
*   **[promptfoo/promptfoo](https://github.com/promptfoo/promptfoo)**
    *   **O que é:** CLI e biblioteca para avaliar prompts, agentes e sistemas RAG, comparar modelos e realizar testes de red team.
    *   **Quando usar:** Para comparar respostas e automatizar avaliações de qualidade e segurança em desenvolvimento ou CI.
    *   **Licença:** 🟢 **MIT**.
*   **[NVIDIA-NeMo/Guardrails](https://github.com/NVIDIA-NeMo/Guardrails)**
    *   **O que é:** Biblioteca para adicionar controles programáveis e políticas de segurança a aplicações conversacionais com LLMs.
    *   **Quando usar:** Para restringir tópicos, validar interações e aplicar regras de segurança em aplicações de IA.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[protectai/llm-guard](https://github.com/protectai/llm-guard)**
    *   **O que é:** Toolkit de segurança para inspecionar e proteger entradas e saídas de interações com LLMs.
    *   **Quando usar:** Para consultar scanners e técnicas de proteção de dados em fluxos com modelos de linguagem.
    *   **Licença:** 🟢 **MIT**.
    *   **Status:** Arquivado no GitHub; o projeto e os modelos associados não recebem manutenção ativa.
*   **[Giskard-AI/giskard-oss](https://github.com/Giskard-AI/giskard-oss)**
    *   **O que é:** Biblioteca open-source para avaliação, testes de red team e geração de testes para sistemas com agentes de IA e LLMs.
    *   **Quando usar:** Para testar riscos e comportamento de agentes e aplicações com LLMs.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[mitre-atlas/atlas-data](https://github.com/mitre-atlas/atlas-data)**
    *   **O que é:** Base de dados oficial do MITRE ATLAS com táticas, técnicas e casos de uso de ataques contra sistemas de IA.
    *   **Quando usar:** Para pesquisar ameaças e mapear riscos em avaliações de segurança de sistemas de IA.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[GenAI-Security-Project/GenAI-LLM-Top10](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10)**
    *   **O que é:** Fonte ativa do OWASP Top 10 para aplicações com LLMs, incluindo a edição de 2026 e materiais de mitigação.
    *   **Quando usar:** Para identificar riscos recorrentes e consultar orientações de segurança para aplicações com LLMs.
    *   **Licença:** **CC BY-SA 4.0**.
*   **[tailscale/tailcat](https://github.com/tailscale/tailcat)**
    *   **O que é:** Ferramenta semelhante ao netcat que conecta a camada de dados do Tailscale sem depender do control plane.
    *   **Quando usar:** Para testar conexões TCP entre máquinas da sua tailnet sem expor serviços à internet pública.
    *   **Licença:** 🟢 **BSD 3-Clause**.
*   **[aboul3la/Sublist3r](https://github.com/aboul3la/Sublist3r)**
    *   **O que é:** Ferramenta para enumerar subdomínios por meio de fontes públicas e mecanismos de busca.
    *   **Quando usar:** Para descobrir subdomínios de domínios sob avaliação autorizada.
    *   **Licença:** 🟠 **GPL 2.0**.
*   **[owasp-amass/amass](https://github.com/owasp-amass/amass)**
    *   **O que é:** Ferramenta de mapeamento de superfície de ataque e descoberta de ativos externos.
    *   **Quando usar:** Para inventariar domínios, subdomínios e relações em avaliações autorizadas.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[blechschmidt/massdns](https://github.com/blechschmidt/massdns)**
    *   **O que é:** Resolver DNS de alto desempenho para consultas em lote e reconhecimento de domínios.
    *   **Quando usar:** Para resolver grandes listas de nomes durante a descoberta autorizada de subdomínios.
    *   **Licença:** 🟠 **GPL 3.0**.
*   **[screetsec/Sudomy](https://github.com/Screetsec/Sudomy)**
    *   **O que é:** Ferramenta de reconhecimento automatizado para enumerar e analisar subdomínios.
    *   **Quando usar:** Para mapear a superfície de domínios sob avaliação autorizada.
    *   **Licença:** 🟢 **MIT**.
*   **[projectdiscovery/chaos-client](https://github.com/projectdiscovery/chaos-client)**
    *   **O que é:** Cliente Go para consultar o banco de dados Chaos da ProjectDiscovery.
    *   **Quando usar:** Para pesquisar subdomínios disponíveis no Chaos durante reconhecimento autorizado.
    *   **Licença:** 🟢 **MIT**.
*   **[projectdiscovery/subfinder](https://github.com/projectdiscovery/subfinder)**
    *   **O que é:** Ferramenta de enumeração passiva de subdomínios.
    *   **Quando usar:** Para reunir subdomínios de fontes públicas sem sondar diretamente cada serviço.
    *   **Licença:** 🟢 **MIT**.
*   **[bee-san/RustScan](https://github.com/bee-san/RustScan)**
    *   **O que é:** Scanner de portas moderno escrito em Rust, com integração a ferramentas como Nmap.
    *   **Quando usar:** Para descobrir portas abertas e encaminhar os resultados para análise de serviços.
    *   **Licença:** 🟠 **GPL 3.0**.
*   **[robertdavidgraham/masscan](https://github.com/robertdavidgraham/masscan)**
    *   **O que é:** Scanner TCP assíncrono de alta velocidade para descoberta de portas.
    *   **Quando usar:** Para inventariar portas em redes próprias ou explicitamente autorizadas.
    *   **Licença:** 🔴 **AGPL 3.0**.
*   **[RedSiege/EyeWitness](https://github.com/RedSiege/EyeWitness)**
    *   **O que é:** Ferramenta que captura telas de sites e coleta informações de cabeçalhos de serviços web.
    *   **Quando usar:** Para registrar evidências visuais de aplicações identificadas em avaliações autorizadas.
    *   **Licença:** 🟠 **GPL 3.0**.
*   **[sensepost/gowitness](https://github.com/sensepost/gowitness)**
    *   **O que é:** Utilitário Go que captura screenshots de páginas usando Chrome headless.
    *   **Quando usar:** Para gerar evidências visuais de um conjunto autorizado de sites e serviços.
    *   **Licença:** 🟠 **GPL 3.0**.
*   **[michenriksen/aquatone](https://github.com/michenriksen/aquatone)**
    *   **O que é:** Ferramenta de reconhecimento visual de domínios que reúne páginas e resultados em relatórios.
    *   **Quando usar:** Para revisar visualmente serviços web encontrados em um domínio.
    *   **Licença:** 🟢 **MIT**.
    *   **Status:** Arquivado no GitHub.
*   **[projectdiscovery/httpx](https://github.com/projectdiscovery/httpx)**
    *   **O que é:** Toolkit HTTP rápido para sondar endpoints e coletar propriedades de respostas web.
    *   **Quando usar:** Para verificar quais hosts respondem por HTTP e reunir metadados em reconhecimento autorizado.
    *   **Licença:** 🟢 **MIT**.
*   **[maurosoria/dirsearch](https://github.com/maurosoria/dirsearch)**
    *   **O que é:** Scanner web para descobrir caminhos e arquivos em aplicações.
    *   **Quando usar:** Para encontrar conteúdo exposto em aplicações próprias ou autorizadas.
    *   **Licença:** Não identificada no repositório.
*   **[epi052/feroxbuster](https://github.com/epi052/feroxbuster)**
    *   **O que é:** Ferramenta recursiva de descoberta de conteúdo web escrita em Rust.
    *   **Quando usar:** Para procurar diretórios e arquivos em aplicações sob avaliação autorizada.
    *   **Licença:** 🟢 **MIT**.
*   **[devanshbatham/ParamSpider](https://github.com/devanshbatham/ParamSpider)**
    *   **O que é:** Utilitário que coleta URLs com parâmetros a partir de arquivos e fontes de web archives.
    *   **Quando usar:** Para montar uma lista de URLs a revisar ou testar em aplicações autorizadas.
    *   **Licença:** 🟢 **MIT**.
*   **[GerbenJavado/LinkFinder](https://github.com/GerbenJavado/LinkFinder)**
    *   **O que é:** Script Python que extrai endpoints e caminhos de arquivos JavaScript.
    *   **Quando usar:** Para mapear rotas referenciadas pelo frontend de aplicações sob avaliação.
    *   **Licença:** 🟢 **MIT**.
*   **[s0md3v/Arjun](https://github.com/s0md3v/Arjun)**
    *   **O que é:** Ferramenta para descobrir parâmetros HTTP em aplicações web.
    *   **Quando usar:** Para identificar parâmetros em endpoints autorizados antes de testes de segurança.
    *   **Licença:** 🔴 **AGPL 3.0**.
*   **[tomnomnom/waybackurls](https://github.com/tomnomnom/waybackurls)**
    *   **O que é:** Ferramenta Go que consulta URLs conhecidas pelo Internet Archive para um domínio.
    *   **Quando usar:** Para recuperar rotas históricas de domínios em atividades de reconhecimento autorizadas.
    *   **Licença:** Não identificada no repositório.
*   **[lc/gau](https://github.com/lc/gau)**
    *   **O que é:** Ferramenta Go que reúne URLs conhecidas por fontes como Wayback Machine, OTX e Common Crawl.
    *   **Quando usar:** Para coletar URLs históricas de um domínio para revisão ou testes autorizados.
    *   **Licença:** 🟢 **MIT**.
*   **[PortSwigger/param-miner](https://github.com/PortSwigger/param-miner)**
    *   **O que é:** Extensão do Burp Suite para descobrir parâmetros ocultos e investigar comportamentos de cache web.
    *   **Quando usar:** Para testar parâmetros e configurações de cache em aplicações autorizadas.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[xmendez/wfuzz](https://github.com/xmendez/wfuzz)**
    *   **O que é:** Fuzzer para aplicações web que substitui campos de requisições por entradas de teste.
    *   **Quando usar:** Para testar rotas, parâmetros e respostas em laboratórios ou aplicações autorizadas.
    *   **Licença:** 🟠 **GPL 2.0**.
*   **[1N3/IntruderPayloads](https://github.com/1N3/IntruderPayloads)**
    *   **O que é:** Coleção de payloads para Burp Intruder, fuzzing, uploads e testes de aplicações web.
    *   **Quando usar:** Como referência de entradas de teste em avaliações autorizadas.
    *   **Licença:** Não identificada no repositório.
*   **[codingo/NoSQLMap](https://github.com/codingo/NoSQLMap)**
    *   **O que é:** Ferramenta automatizada para identificar e testar riscos em bancos de dados NoSQL e aplicações web.
    *   **Quando usar:** Para testar a segurança de aplicações NoSQL próprias ou autorizadas.
    *   **Licença:** 🟠 **GPL 3.0**.
*   **[s0md3v/XSStrike](https://github.com/s0md3v/XSStrike)**
    *   **O que é:** Scanner de segurança para detectar vulnerabilidades de Cross-Site Scripting (XSS).
    *   **Quando usar:** Para avaliar aplicações web próprias ou autorizadas quanto a XSS.
    *   **Licença:** 🟠 **GPL 3.0**.
*   **[hahwul/dalfox](https://github.com/hahwul/dalfox)**
    *   **O que é:** Scanner e toolkit de automação para testes de XSS.
    *   **Quando usar:** Para verificar vulnerabilidades XSS em aplicações sob sua responsabilidade.
    *   **Licença:** 🟢 **MIT**.
*   **[mandatoryprogrammer/xsshunter](https://github.com/mandatoryprogrammer/xsshunter)**
    *   **O que é:** Versão portátil do serviço XSS Hunter para identificar ocorrências de XSS cego em testes.
    *   **Quando usar:** Para detectar chamadas de payloads de teste em aplicações autorizadas.
    *   **Licença:** 🟢 **MIT**.
*   **[swisskyrepo/SSRFmap](https://github.com/swisskyrepo/SSRFmap)**
    *   **O que é:** Ferramenta de fuzzing e teste de vulnerabilidades de Server-Side Request Forgery (SSRF).
    *   **Quando usar:** Para avaliar controles contra SSRF em laboratórios e aplicações autorizadas.
    *   **Licença:** 🟢 **MIT**.
*   **[s0md3v/Corsy](https://github.com/s0md3v/Corsy)**
    *   **O que é:** Scanner para detectar configurações incorretas de CORS.
    *   **Quando usar:** Para revisar políticas de compartilhamento entre origens em aplicações autorizadas.
    *   **Licença:** 🟠 **GPL 3.0**.
*   **[assetnote/h2csmuggler](https://github.com/assetnote/h2csmuggler)**
    *   **O que é:** Ferramenta para testar ataques de request smuggling relacionados à conversão HTTP/2 cleartext (h2c).
    *   **Quando usar:** Para avaliar proxies e aplicações próprias quanto a problemas de h2c e request smuggling.
    *   **Licença:** 🔴 **AGPL 3.0**.
*   **[defparam/smuggler](https://github.com/defparam/smuggler)**
    *   **O que é:** Ferramenta Python para testar request smuggling e dessincronização de requisições HTTP.
    *   **Quando usar:** Para verificar servidores e proxies em avaliações autorizadas.
    *   **Licença:** 🟢 **MIT**.
*   **[urbanadventurer/WhatWeb](https://github.com/urbanadventurer/WhatWeb)**
    *   **O que é:** Scanner web que identifica tecnologias e características de sites.
    *   **Quando usar:** Para inventariar a tecnologia exposta por aplicações sob avaliação autorizada.
    *   **Licença:** 🟠 **GPL 2.0**.
*   **[megadose/holehe](https://github.com/megadose/holehe)**
    *   **O que é:** Ferramenta OSINT que verifica em quais serviços online um endereço de e-mail está registrado.
    *   **Quando usar:** Para auditorias autorizadas de exposição de e-mails e contas.
    *   **Licença:** 🟠 **GPL 3.0**.
*   **[alpkeskin/mosint](https://github.com/alpkeskin/mosint)**
    *   **O que é:** Ferramenta automatizada de OSINT para reunir informações públicas associadas a e-mails.
    *   **Quando usar:** Para investigações autorizadas de exposição de e-mails.
    *   **Licença:** 🟢 **MIT**.
*   **[CybeDefend/cybedefend](https://github.com/CybeDefend/cybedefend)**
    *   **O que é:** Plataforma agentic de gestão da postura de segurança de aplicações (ASPM), apresentada como alternativa open-source a ferramentas Snyk.
    *   **Quando usar:** Para executar e organizar auditorias de segurança em repositórios e aplicações próprias.
    *   **Licença:** 🔴 **AGPL 3.0**.
*   **[soxoj/maigret](https://github.com/soxoj/maigret)**
    *   **O que é:** Ferramenta OSINT que pesquisa nomes de usuário em milhares de sites e organiza os resultados em um relatório.
    *   **Quando usar:** Para investigações autorizadas de exposição de perfis, respeitando a privacidade e as regras dos serviços consultados.
    *   **Licença:** 🟢 **MIT**.
*   **[perplexityai/bumblebee](https://github.com/perplexityai/bumblebee)**
    *   **O que é:** Scanner somente de leitura que verifica metadados de pacotes, extensões e ferramentas de desenvolvimento instalados em busca de exposição a riscos da cadeia de suprimentos.
    *   **Quando usar:** Para inspecionar ambientes de desenvolvimento e identificar componentes associados a comprometimentos conhecidos.
    *   **Licença:** 🟢 **Apache 2.0**.

---

## 📈 Finanças & Mercados

*   **[gabrielbuzziv/emissor-nfse-nacional](https://github.com/gabrielbuzziv/emissor-nfse-nacional)**
    *   **O que é:** Emissor de NFS-e nacional com integração à API do sistema nacional.
    *   **Quando usar:** Avaliar a emissão de notas fiscais de serviço em aplicações brasileiras.
    *   **Licença:** 🟢 **MIT**.
*   **[Fincept-Corporation/FinceptTerminal](https://github.com/Fincept-Corporation/FinceptTerminal)**
    *   **O que é:** Aplicação financeira com ferramentas de análise de mercado, pesquisa de investimentos e dados econômicos.
    *   **Quando usar:** Para explorar dados de mercado e indicadores econômicos em um terminal de análise.
    *   **Licença:** 🔴 **AGPL 3.0**.
*   **[ReceitaFederal/calculadora-rtc-simples-nacional](https://github.com/ReceitaFederal/calculadora-rtc-simples-nacional)**
    *   **O que é:** API REST da Receita Federal para calcular CBS e IBS em operações do Simples Nacional no contexto da Reforma Tributária do Consumo.
    *   **Quando usar:** Para consultar a implementação de cálculos e integrar serviços que lidam com operações desse regime.
    *   **Licença:** 🟢 **MIT**.
*   **[ReceitaFederal/calculadora-rtc-regime-regular](https://github.com/ReceitaFederal/calculadora-rtc-regime-regular)**
    *   **O que é:** API REST da Receita Federal para cálculos de CBS, IBS e Imposto Seletivo no regime regular, com tabelas e validações tributárias.
    *   **Quando usar:** Para integrar cálculos e validações da Reforma Tributária do Consumo em sistemas fiscais.
    *   **Licença:** 🟢 **MIT**.
*   **[ReceitaFederal/calculadora-rtc-gerador-danfse](https://github.com/ReceitaFederal/calculadora-rtc-gerador-danfse)**
    *   **O que é:** Serviço HTTP em Go que gera o PDF da DANFSe a partir do XML de uma NFS-e.
    *   **Quando usar:** Para gerar a representação auxiliar em PDF de uma NFS-e recebida em XML.
    *   **Licença:** 🟢 **MIT**.

## 🎯 Prospecção, Dados Comerciais & Geração de Leads

*   **[AminForou/mcp-gsc](https://github.com/AminForou/mcp-gsc)**
    *   **O que é:** Servidor MCP para consultar dados do Google Search Console.
    *   **Quando usar:** Analisar consultas e desempenho orgânico com agentes.
    *   **Licença:** 🟢 **MIT**.
*   **[dataforseo/mcp-server-typescript](https://github.com/dataforseo/mcp-server-typescript)**
    *   **O que é:** Servidor MCP em TypeScript para a API DataForSEO.
    *   **Quando usar:** Consultar dados de SEO e marketing em fluxos de agentes.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[PostHog/mcp](https://github.com/PostHog/mcp)**
    *   **O que é:** Servidor MCP do PostHog para análise de produtos. Repositório arquivado.
    *   **Quando usar:** Consultar a integração existente com dados de produto.
    *   **Licença:** 🟢 **MIT**.
*   **[pipeboard-co/meta-ads-mcp](https://github.com/pipeboard-co/meta-ads-mcp)**
    *   **O que é:** Servidor MCP para anúncios da Meta. Repositório arquivado.
    *   **Quando usar:** Consultar a integração com campanhas da Meta.
    *   **Licença:** 🟣 **BSL 1.1 (restrições de produção; consulte os termos)**.
*   **[googleads/google-ads-mcp](https://github.com/googleads/google-ads-mcp)**
    *   **O que é:** Servidor MCP para consultar e operar dados do Google Ads.
    *   **Quando usar:** Integrar análises de campanhas a agentes.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[gomarble-ai/facebook-ads-mcp-server](https://github.com/gomarble-ai/facebook-ads-mcp-server)**
    *   **O que é:** Servidor MCP para dados de anúncios do Facebook.
    *   **Quando usar:** Consultar campanhas e métricas de anúncios com agentes.
    *   **Licença:** 🟢 **MIT**.
*   **[googleanalytics/google-analytics-mcp](https://github.com/googleanalytics/google-analytics-mcp)**
    *   **O que é:** Servidor MCP para APIs do Google Analytics.
    *   **Quando usar:** Consultar relatórios e propriedades do Analytics com agentes.
    *   **Licença:** 🟢 **Apache 2.0**.
*   **[joeyism/linkedin_scraper](https://github.com/joeyism/linkedin_scraper)**
    *   **O que é:** Biblioteca Python para coletar dados de perfis do LinkedIn.
    *   **Quando usar:** Para estudar integrações e coleta de dados profissionais em projetos autorizados.
    *   **Licença:** 🟠 **GPL v3**
*   **[speedyapply/JobSpy](https://github.com/speedyapply/JobSpy)**
    *   **O que é:** Biblioteca para buscar vagas em sites como LinkedIn, Indeed, Glassdoor e outros.
    *   **Quando usar:** Para agregar anúncios de emprego em pesquisas ou ferramentas próprias.
    *   **Licença:** 🟢 **MIT**
*   **[omkarcloud/google-maps-scraper](https://github.com/omkarcloud/google-maps-scraper)**
    *   **O que é:** Scraper de empresas no Google Maps que coleta contatos e outros dados comerciais.
    *   **Quando usar:** Para montar listas de empresas locais a partir de pesquisas por região e categoria.
    *   **Licença:** 🟢 **MIT**
*   **[eracle/OpenOutreach](https://github.com/eracle/OpenOutreach)**
    *   **O que é:** Agente open-source de prospecção B2B que pesquisa empresas, qualifica contatos e prepara e-mails.
    *   **Quando usar:** Para pesquisar prospects e preparar outreach a partir de critérios definidos.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[filip-michalsky/SalesGPT](https://github.com/filip-michalsky/SalesGPT)**
    *   **O que é:** Agente de vendas com IA para conversas e prospecção automatizadas.
    *   **Quando usar:** Para prototipar interações de vendas conduzidas por um agente conversacional.
    *   **Licença:** 🟢 **MIT**
*   **[Mahanaicoach/google-maps-scraper-kit](https://github.com/Mahanaicoach/google-maps-scraper-kit)**
    *   **O que é:** Scraper de Google Maps em Python que exporta dados de estabelecimentos para CSV.
    *   **Quando usar:** Para coletar e organizar dados de empresas locais sem configurar uma API paga.
    *   **Licença:** 🔴 **AGPL v3**
*   **[zubair-trabzada/ai-sales-team-claude](https://github.com/zubair-trabzada/ai-sales-team-claude)**
    *   **O que é:** Conjunto de skills e agentes para pesquisa de prospects, qualificação e criação de materiais de vendas no Claude Code.
    *   **Quando usar:** Para estruturar tarefas de pesquisa e preparação comercial com agentes de código.
    *   **Licença:** 🟢 **MIT**
*   **[kiryano/Scout](https://github.com/kiryano/Scout)**
    *   **O que é:** Ferramenta de geração de leads que pesquisa perfis em redes sociais e localiza e-mails em biografias.
    *   **Quando usar:** Para reunir dados de contato públicos em fluxos de pesquisa comercial autorizados.
    *   **Licença:** 🟢 **MIT**
*   **[josephlimtech/linkedin-profile-scraper-api](https://github.com/josephlimtech/linkedin-profile-scraper-api)**
    *   **O que é:** API que retorna dados estruturados de perfis do LinkedIn em JSON.
    *   **Quando usar:** Para experimentar a extração de campos de perfil em integrações próprias.
    *   **Licença:** 🟢 **MIT**
*   **[Madi-S/Lead-Generation](https://github.com/Madi-S/Lead-Generation)**
    *   **O que é:** Coleção de técnicas e scripts para geração de leads em massa.
    *   **Quando usar:** Como referência para automatizar tarefas de prospecção sem interface gráfica.
    *   **Licença:** 🟢 **MIT**
*   **[mishakorzik/MailFinder](https://github.com/mishakorzik/MailFinder)**
    *   **O que é:** Ferramenta OSINT que procura e-mails a partir de nomes e sobrenomes.
    *   **Quando usar:** Para localizar contatos profissionais em pesquisas de fontes públicas.
    *   **Licença:** 🟠 **GPL v3**
*   **[gaspa93/googlemaps-scraper](https://github.com/gaspa93/googlemaps-scraper)**
    *   **O que é:** Scraper voltado à coleta de avaliações do Google Maps.
    *   **Quando usar:** Para analisar avaliações públicas de estabelecimentos.
    *   **Licença:** 🟠 **GPL v3**
*   **[Josue87/EmailFinder](https://github.com/Josue87/EmailFinder)**
    *   **O que é:** Ferramenta que busca endereços de e-mail associados a um domínio em mecanismos de busca.
    *   **Quando usar:** Para encontrar contatos publicados em fontes abertas.
    *   **Licença:** 🟠 **GPL v3**
    *   **Status:** Arquivado no GitHub.
*   **[kaymen99/sales-outreach-automation-langgraph](https://github.com/kaymen99/sales-outreach-automation-langgraph)**
    *   **O que é:** Fluxo de agentes LangGraph para pesquisa, qualificação e preparação de mensagens de outreach.
    *   **Quando usar:** Para estudar pipelines de prospecção personalizados com agentes de IA.
    *   **Licença:** Não identificada no repositório.
*   **[conor-is-my-name/google-maps-scraper](https://github.com/conor-is-my-name/google-maps-scraper)**
    *   **O que é:** Scraper de dados empresariais do Google Maps.
    *   **Quando usar:** Para experimentar a coleta de informações comerciais em pesquisas locais.
    *   **Licença:** 🟢 **MIT**
*   **[xiongQvQ/AI_Find_Customer](https://github.com/xiongQvQ/AI_Find_Customer)**
    *   **O que é:** Sistema de prospecção B2B com IA que pesquisa empresas, extrai leads e ajuda a qualificá-los.
    *   **Quando usar:** Para explorar um fluxo de descoberta e qualificação de clientes potenciais.
    *   **Licença:** 🟢 **MIT**
*   **[toofast1/awesome-ai-lead-generation](https://github.com/toofast1/awesome-ai-lead-generation)**
    *   **O que é:** Lista curada de ferramentas de IA para encontrar clientes, monitorar sinais e automatizar outreach.
    *   **Quando usar:** Para descobrir ferramentas e referências de geração de leads com IA.
    *   **Licença:** 🟢 **MIT**
*   **[sunmughan/meta-automation](https://github.com/sunmughan/meta-automation)**
    *   **O que é:** Agente de automação e geração de leads para Instagram e Threads.
    *   **Quando usar:** Para explorar fluxos automatizados de descoberta e interação nessas redes.
    *   **Licença:** 🟢 **MIT**
*   **[Awaisali36/50k-lead-generation-system](https://github.com/Awaisali36/50k-lead-generation-system)**
    *   **O que é:** Sistema de geração e qualificação de leads que combina Apollo, busca Google, LinkedIn e n8n.
    *   **Quando usar:** Para estudar pipelines de enriquecimento e pontuação de leads B2B.
    *   **Licença:** 🟢 **MIT**
*   **[mfrye/email-finder](https://github.com/mfrye/email-finder)**
    *   **O que é:** Ferramenta para pesquisar endereços de e-mail associados a uma pessoa ou organização.
    *   **Quando usar:** Para localizar contatos em pesquisas profissionais.
    *   **Licença:** 🟢 **MIT**
*   **[LeadGenerationTools/google-maps-extractor](https://github.com/LeadGenerationTools/google-maps-extractor)**
    *   **O que é:** Extensão Chrome para exportar leads empresariais encontrados no Google Maps.
    *   **Quando usar:** Para salvar resultados de pesquisas locais em arquivos CSV.
    *   **Licença:** 🟢 **Apache 2.0**
*   **[codewithharit/Email-Scraper](https://github.com/codewithharit/Email-Scraper)**
    *   **O que é:** Extensão de navegador para localizar endereços de e-mail em páginas web.
    *   **Quando usar:** Para identificar contatos publicados nos sites que estiver consultando.
    *   **Licença:** Não identificada no repositório.
*   **[Anonym0usWork1221/GMapsScraper](https://github.com/Anonym0usWork1221/GMapsScraper)**
    *   **O que é:** Scraper multithread para coletar dados de empresas no Google Maps e exportá-los em diferentes formatos.
    *   **Quando usar:** Para testar coleta de informações de negócios em pesquisas locais.
    *   **Licença:** 🟢 **MIT**
*   **[Kandid-ai/AgentSDR](https://github.com/Kandid-ai/AgentSDR)**
    *   **O que é:** CRM self-hosted com agente de vendas, sequências de e-mail, outreach por LinkedIn e WhatsApp e triagem de respostas.
    *   **Quando usar:** Para gerir prospecção e conversas comerciais em uma única aplicação própria.
    *   **Licença:** 🟢 **MIT**
*   **[ozhehkovski/geoleadscraper](https://github.com/ozhehkovski/geoleadscraper)**
    *   **O que é:** Extensão Chrome para extrair leads de Google Maps, Yandex Maps e 2GIS.
    *   **Quando usar:** Para reunir dados de empresas locais e exportar para CSV ou Excel.
    *   **Licença:** 🟢 **MIT**
*   **[GURPREETKAURJETHRA/AI-Lead-Generation-Agent](https://github.com/GURPREETKAURJETHRA/AI-Lead-Generation-Agent)**
    *   **O que é:** Agente de IA que busca e qualifica potenciais clientes a partir de conteúdo do Quora.
    *   **Quando usar:** Para experimentar um fluxo de descoberta de leads com Firecrawl e integração com planilhas.
    *   **Licença:** 🟢 **MIT**
*   **[creativeJoe007/google-leads-scraper](https://github.com/creativeJoe007/google-leads-scraper)**
    *   **O que é:** Ferramenta para extrair e-mails e telefones de resultados de busca do Google.
    *   **Quando usar:** Para reunir contatos comerciais encontrados em páginas públicas.
    *   **Licença:** Não identificada no repositório.
*   **[eryderlee/Free-LinkedIN-Leads-Scraper](https://github.com/eryderlee/Free-LinkedIN-Leads-Scraper)**
    *   **O que é:** Workflow n8n para montar listas de leads do LinkedIn usando nós de busca.
    *   **Quando usar:** Para estudar automações de prospecção integradas a workflows n8n.
    *   **Licença:** Não identificada no repositório.
