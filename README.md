# Anna Application - README

Anna Application é uma interface no-code para gerenciamento de conversas com IA, construída com base no **Directus** e **n8n**. Integra-se ao **Chatwoot**, utiliza **RabbitMQ** para filas, e processa mensagens em texto, áudio, imagem e documentos, com suporte a aprendizado contínuo via RAG (Retrieval-Augmented Generation).

---

## Funcionalidades

### Implantação Automatizada de Workflows
- Criação e atualização de workflows no **n8n**:
  - **Anna v2** e **Anna Tools v2** implantados automaticamente.
  - Suporte para sobrescrever ou preservar versões antigas.

### Filas
- Gerenciamento de filas via **RabbitMQ**:
  - Filas: `n8n-main`, `dlx-queue`.
  - Garante entrega confiável e escalável de mensagens.

### Directus
- Sincronização a cada 5 minutos:
  - Modelos de IA do **OpenRouter**.
  - Modelos de áudio do **ElevenLabs** (incluindo vozes personalizadas via API key).
- Atualização do schema do **Directus**.
- Monitoramento da tabela `vectors` no **PostgreSQL** com notificações de mudanças.
- Sincronização automática de fotos de leads.

### Gerenciamento de Mensagens e Comunicação
- **Processamento Inteligente de Mensagens**:
  - Integração com **Chatwoot** para canais:
    - WhatsApp, Instagram, Line, Telegram, API.
  - **Debouncer**:
    - Concatena mensagens para entender o contexto.
    - Reprocessa mensagens em caso de novas entradas antes do envio.
    - Remove duplicatas e reordena mensagens.
    - Suporta: texto, áudio, imagens, documentos (PDF, TXT, extensões compatíveis com **Jina.Ai**).
  - **Update History**:
    - Armazena histórico e contexto, incluindo mensagens de usuários e agentes (parâmetros `user` e `assistant`).
- **Respostas Automatizadas**:
  - Integração com modelos de IA (e.g., OpenAI) para respostas personalizadas.
  - Suporte a texto e áudio.
  - Segmentação de mensagens para envio otimizado.
- **Gerenciamento de Conversas**:
  - Mantém histórico e contexto.
  - Abre/fecha conversas no **Chatwoot** com base em regras de inatividade (downtime).
  - Permite intervenção humana:
    - IA pausa respostas se a conversa estiver aberta no **Chatwoot**.
    - Abertura automática de conversas, se habilitado.

### Recuperação de Informações e Aprendizado Contínuo
- **RAG (Retrieval-Augmented Generation)**:
  - Conexão com banco vetorial (**Pinecone**) para busca de informações.
  - Enriquecimento de respostas com dados de documentos e URLs.
  - Adição de novos conhecimentos via **Directus** (scraping ou upload de arquivos compatíveis com **Jina.Ai**).
- **Qualidade da Informação**:
  - Atualização contínua de dados no **Directus** e **Pinecone**.
  - Gerenciamento de status (ativo/desativado) de vetores.
- **Vector Store**:
  - Processa documentos:
    - Cria links no **Minio** para **Jina.Ai**.
    - Gera chunks e descrições com **Gemini**.
    - Cria vetores no formato pergunta-resposta (trecho, question, answer, perguntas similares).

### Otimização e Controle
- **Personalização**:
  - Regras para respostas em grupos de WhatsApp:
    - Não responder, responder quando marcada, ou sempre responder.
  - Ferramenta `set_timer` para agendar chamadas.
- **Cache**:
  - Uso de **Redis** para mensagens temporárias e otimização de processamento.
- **Limpeza de Redis**:
  - Rotina automática para garantir operação contínua.

### Backup e Monitoramento
- **Backup no GitHub**:
  - Armazena e atualiza modelos (**OpenRouter**, **ElevenLabs**) e configurações.
  - Estrutura do repositório:
    ```
    /n8n.exemplo.com
      /stacks
      /workflow
      /credentials
      schema.json
    ```
  - Backup de:
    - **Portainer**: Stacks.
    - **n8n**: Workflows, credenciais.
    - **Directus**: Schema.
  - Compara e atualiza arquivos, criando novos se necessário.
- **Monitoramento**:
  - Logs detalhados de requisições e respostas.
- **Gerenciamento de Fluxos de Tempo**:
  - Automação de processos em tempo real ou por intervalos.

### Releases e Atualizações
- Recuperação de releases do repositório privado da **Bitfy** no **GitHub**.
- Implanta a versão mais recente.

### Módulos (MCPs)
- **Agendamento**:
  - Operações: `create`, `update`, `query`, `delete`, `query-slots` (retorna horários livres).
- **Temporizador**:
  - Configura timers para ações futuras.
- **Reiniciar Conversas**:
  - Comando “Limpe histórico” em ambiente de teste (requer permissão de admin no **Directus**).
- **Clickup**:
  - Integração com tarefas e projetos.
- **Backup**:
  - Gerencia backups de recursos críticos.
- **Erros**:
  - Monitoramento e tratamento de falhas.

---

## Requisitos
- **n8n**: Para execução de workflows.
- **Directus**: Gerenciamento de dados e configurações.
- **RabbitMQ**: Filas e exchanges.
- **Redis**: Cache de mensagens.
- **PostgreSQL**: Banco de dados principal.
- **Pinecone**: Banco vetorial para RAG.
- **Chatwoot**: Integração com canais de comunicação.
- **APIs**:
  - **OpenRouter**: Modelos de IA.
  - **ElevenLabs**: Modelos de áudio.
  - **Jina.Ai**: Processamento de documentos.
- **GitHub**: Repositório para backups e releases.
- **Minio**: Armazenamento de arquivos.

---

## Instalação
1. **Baixe o arquivo `installer.json`**:
   - Acesse a release mais recente no repositório privado da **Bitfy** no GitHub.
   - Faça o download do arquivo `installer.json`, que contém as tags correspondentes aos fluxos do **n8n**.
2. **Configure o ambiente**:
   - Certifique-se de que **n8n**, **Directus**, **RabbitMQ**, **Redis**, **PostgreSQL**, **Pinecone**, **Chatwoot** e **Minio** estão instalados e acessíveis.
   - Configure as variáveis de ambiente no arquivo `.env`:
     - Chaves de API (**OpenRouter**, **ElevenLabs**, **Jina.Ai**).
     - Conexões com **Directus**, **RabbitMQ**, **Redis**, **Pinecone**, **Chatwoot**.
3. **Execute o instalador no n8n**:
   - Importe o arquivo `installer.json` no seu ambiente **n8n**.
   - O instalador irá:
     - Clonar os fluxos **Anna v2** e **Anna Tools v2** para o seu **n8n**, utilizando as tags definidas na release.
     - Criar as filas `n8n-main` e `dlx-queue` no **RabbitMQ**.
     - Copiar o schema do **Directus** para o seu ambiente.
     - Copiar os flows do **Directus** para sincronização de dados.
4. **Valide a instalação**:
   - Verifique se os fluxos estão ativos no **n8n**.
   - Confirme que as filas estão configuradas no **RabbitMQ**.
   - Acesse o **Directus** para garantir que o schema e os flows foram aplicados corretamente.
5. **Sincronize os serviços**:
   - Execute os workflows iniciais no **n8n** para iniciar a sincronização com **OpenRouter**, **ElevenLabs** e outros serviços.

---

## Uso
- Acesse o frontend do **Directus** para gerenciar configurações, adicionar conhecimentos ou monitorar vetores.
- Configure regras de resposta no **Chatwoot** e integre canais (WhatsApp, Telegram, etc.).
- Use o comando “Limpe histórico” em ambiente de teste para reiniciar conversas (requer permissão de admin).
- Monitore logs no **n8n** ou **Directus** para depuração.

---

## Contribuição
1. Faça um fork do repositório.
2. Crie uma branch para sua feature:
   ```bash
   git checkout -b feature/nova-funcionalidade
   ```
3. Commit suas mudanças:
   ```bash
   git commit -m "Adiciona nova funcionalidade"
   ```
4. Envie para o repositório remoto:
   ```bash
   git push origin feature/nova-funcionalidade
   ```
5. Abra um Pull Request.

---

## Licença
Proprietário: **Bitfy**  
Uso restrito ao repositório privado. Contate a equipe para mais detalhes.

---

## Licença

Este projeto, **framework da Anna v2**, está disponível para uso exclusivamente por membros do **Círculo Secreto Bitfy AI**. O uso deste código está sujeito às diretrizes e restrições estabelecidas em nossa licença. Para uso comercial, notificação prévia é necessária. Confira os detalhes completos aqui: [Termos da Licença](https://www.notion.so/Termos-da-Licen-a-da-Anna-v2-16ef4e8ddaff800391b8ef238a02b128).

---

## Diretrizes de Uso

Veja alguns exemplos do que você **pode** e **não pode** fazer com o framework:

- **Aprender com o código?** ✅
- **Usar em projetos educacionais?** ✅
- **Desenvolver projetos pessoais não comerciais?** ✅
- **Utilizar para fins comerciais sem notificação?** ❌
- **Compartilhar o código com terceiros?** ❌
- **Publicar em repositórios públicos?** ❌
- **Reivindicar como seu próprio trabalho?** ❌
- **Vender ou sublicenciar?** ❌
- **Criar produtos concorrentes?** ❌

Estas são diretrizes gerais. O uso do framework deve seguir rigorosamente os termos da licença. Confira os detalhes completos no link acima.

---

### Informações Adicionais

1. **Fins Educacionais:** O uso para aprendizado ou desenvolvimento de habilidades é permitido e incentivado.
2. **Uso Comercial:** É necessário nos informar por escrito antes de utilizar o framework em projetos comerciais.
3. **Propriedade Intelectual:** Todos os direitos sobre o **framework da Anna v2** são reservados à **Bitfy AI Tecnologia & Educação LTDA**.

Caso tenha dúvidas ou queira consultar nossa licença completa, acesse: [Termos da Licença](https://www.notion.so/Termos-da-Licen-a-da-Anna-v2-16ef4e8ddaff800391b8ef238a02b128).

Se precisar de mais informações, entre em contato diretamente conosco.
