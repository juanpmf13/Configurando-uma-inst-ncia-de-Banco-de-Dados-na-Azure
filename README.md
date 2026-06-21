# Configuração de Banco de Dados na Microsoft Azure

Este repositório foi criado para documentar o aprendizado, resumos e o passo a passo prático sobre a configuração de instâncias de Banco de Dados na plataforma Microsoft Azure para dar suporte a aplicações estruturadas, como projetos baseados na arquitetura MVC.

---

## 🚀 O que é a Azure SQL Database?
A Azure oferece diversas soluções de armazenamento. O **Azure SQL Database** é um serviço de banco de dados relacional totalmente gerenciado (PaaS - Plataforma como Serviço) baseado na última versão estável do Microsoft SQL Server. 

### Principais Benefícios do Modelo PaaS:
* **Manutenção Automatizada:** Atualizações de patches do S.O. e do motor SQL são feitas pela Microsoft.
* **Backups Automáticos:** Gerenciados nativamente com políticas de recuperação configuráveis.
* **Alta Disponibilidade:** Garantia de SLA sem a necessidade de configurar clusters complexos manualmente.

---

## 🛠️ Passo a Passo Completo da Configuração Prática

Abaixo está o fluxo detalhado e cronológico extraído de todas as etapas do laboratório para o provisionamento e validação da infraestrutura, mapeado com as respectivas capturas de tela:

### 1. Acesso e Seleção do Serviço
* Acesse o [Portal da Azure](https://portal.azure.com/).
* Na página inicial do portal, clique no botão principal **"Criar um recurso"** (identificado pelo ícone de soma `+`).
* Na lista de categorias do Marketplace, navegue até **Bancos de dados** ou utilize a barra de pesquisa de serviços populares para localizar e selecionar a opção **"SQL Database"**.

![Passo 1 - Criar um recurso](images/1.png)

### 2. Detalhes do Projeto e Grupo de Recursos (Aba: Básicos)
* **Assinatura:** Selecione a sua assinatura ativa (no laboratório, foi utilizada a *Azure subscription 1*).
* **Grupo de Recursos (Resource Group):** Funciona como um container lógico para organizar os recursos de uma mesma solução. Clique em *“Criar novo”* logo abaixo do campo e defina o nome do grupo como **`sistemamvc`**.

![Passo 2 - Configuração do Grupo de Recursos](images/2.png)

### 3. Detalhes do Banco de Dados e Criação do Servidor Lógico
* **Nome do banco de dados:** Insira o identificador do banco de dados. No caso prático do projeto, o nome definido foi **`contatos`**.
* **Servidor:** Um banco de dados SQL na Azure necessita de um servidor lógico hospedado para gerenciá-lo. Como não havia um servidor existente, clique no link **“Criar novo”** logo abaixo do campo de seleção para abrir a janela lateral de configuração do servidor.

![Passo 3 - Definição do Nome do Banco](images/3.png)

### 4. Configuração do Servidor SQL (`Criar Servidor do Banco de Dados SQL`)
Dentro do painel lateral, preencha os parâmetros de provisionamento do servidor:
* **Nome do servidor:** Escolha um nome globalmente exclusivo na nuvem Azure. O nome escolhido foi **`sistemamvc`** (o que gera automaticamente o endpoint DNS público `sistemamvc.database.windows.net`).
* **Localização:** Região geográfica do data center onde os dados ficarão armazenados. A opção selecionada foi **`(US) East US`**.

![Passo 4 - Inicialização da Criação do Servidor](images/4.png)

* **Método de Autenticação:** Marque a opção **"Usar autenticação SQL"**.
* **Credenciais de Administrador:** Defina um nome para o *Logon do administrador do servidor* (ex: um usuário admin do banco), configure uma senha robusta nos campos *Senha* e *Confirmar senha* e clique em **OK** para retornar à tela principal.

![Passo 5 - Configuração das Credenciais do Servidor](images/5.png)

### 5. Computação, Armazenamento e Redundância (Aba: Básicos)
Ao retornar para a página de criação do Banco de Dados SQL, configure o dimensionamento e as políticas de custos:
* **Deseja usar o pool elástico SQL?:** Selecione **Não** (esta opção permite compartilhar recursos de hardware entre múltiplos bancos de dados, o que não é necessário para este cenário isolado).

![Passo 6 - Retorno à Tela Principal com Servidor Criado](images/6.png)

* **Computação + armazenamento:** O instrutor clicou em *“Configurar banco de dados”* para acessar o painel de **Nível de serviço e computação**.

![Passo 7 - Seleção da Configuração de Hardware](images/7.png)

* Foi mantida a camada de serviço tradicional **Standard** (voltada para cargas de trabalho com requisitos de desempenho típicos), configurada especificamente com **10 DTUs** (Database Transaction Units) e tamanho máximo de dados limitado a **250 GB** (Gerando um custo estimado estável de 14.72 USD/mês).

![Passo 8 - Painel de Definição de Camada Standard e DTUs](images/8.png)

* **Redundância do armazenamento de backup:** Por padrão, a Azure sugere a redundância geográfica (RA-GRS). Para fins de laboratório acadêmico e otimização drástica de custos da assinatura, a opção foi intencionalmente alterada para **"Armazenamento de backup com redundância local"** (LRS).

![Passo 9 - Alteração da Redundância de Backup](images/9.png)

* Após preencher estes campos, clique no botão **"Avançar: Rede >"** na parte inferior da tela.

![Passo 10 - Conclusão da Aba Básicos](images/10.png)

### 6. Configurações de Rede e Conectividade (Aba: Rede)
Esta aba controla como o mundo externo e outros recursos internos da Azure vão interagir com o servidor SQL:
* **Método de conectividade:** No laboratório, para isolar completamente o ambiente durante a criação, o instrutor selecionou a opção **"Sem acesso"**. Isso significa que nenhum endpoint público ou privado será aberto automaticamente, bloqueando qualquer tentativa externa de login.

![Passo 11 - Configuração de Conectividade como Sem Acesso](images/11.png)

* **Política de conexão:** Mantida como **"Padrão"** (o gateway gerencia se a conexão usará Redirecionamento ou Proxy com base na origem).
* **Conexões criptografadas:** A Azure força por padrão o uso de TLS (Transport Layer Security) para todas as conexões de rede, garantindo que os dados em trânsito permaneçam criptografados.

![Passo 12 - Revisão das Opções de Rede e TLS](images/12.png)

### 7. Configurações Avançadas e Camadas de Proteção (Abas Omitidas no Vídeo)

Para complementar a documentação e fornecer uma visão holística da plataforma Azure, abaixo estão detalhadas as abas complementares que passaram pelas configurações padrões:

#### Aba: Segurança
Esta seção lida com a governança, proteção ativa e auditoria dos dados confidenciais armazenados:
* **Microsoft Defender para Nuvem (Azure Defender for SQL):** Ferramenta integrada de segurança que monitora o banco continuamente em busca de vulnerabilidades e atividades anômalas. No laboratório, permaneceu desabilitado ou em período de avaliação gratuita para não gerar custos.
* **Criptografia de Dados Transparente (TDE):** Ativada por padrão na Azure. Ela protege os dados em repouso criptografando os arquivos fisicamente no disco.
* **Identidade Gerenciada (Managed Identity):** Permite atribuir uma identidade de recurso do Azure ao servidor SQL para autenticação segura em outros serviços (como o *Azure Key Vault*).

![Passo 13 - Visão Geral da Aba de Segurança](images/13.png)

#### Aba: Configurações Adicionais
Contém parâmetros técnicos sobre o estado inicial e o comportamento operacional do motor SQL:
* **Fonte de dados (Data Source):** Permite definir se o banco deve nascer vazio (**"Nenhum"**), ser restaurado a partir de um backup existente (**"Backup"**) ou ser populado com um banco de testes para validações (**"Banco de dados de exemplo"**). O instrutor manteve a opção **"Nenhum"** para criar um banco limpo para o projeto de contatos.
* **Agrupamento do banco de dados (Collation):** Define as regras de ordenação e comparação de strings. O padrão da Azure para SQL Server é `SQL_Latin1_General_CP1_CI_AS`.
* **Janela de manutenção (Maintenance Window):** Permite escolher a janela de horário em que a Microsoft pode aplicar atualizações de infraestrutura agendadas no seu banco de dados PaaS.

![Passo 14 - Visão Geral da Aba de Configurações Adicionais](images/14.png)

#### Aba: Rótulos (Tags)
* **Finalidade corporativa:** Rótulos consistem em pares de `Chave: Valor` utilizados para categorizar os recursos do Azure. Eles facilitam a filtragem em relatórios de faturamento consolidados. Nenhuma tag foi inserida nesta etapa do laboratório.

![Passo 15 - Visão Geral da Aba de Rótulos (Tags)](images/15.png)

### 8. Validação e Execução (Aba: Revisar + criar)
* O assistente da Azure compila todas as escolhas feitas nas abas anteriores e executa um script interno de validação lógica.
* Assim que o topo da página exibe a barra verde com o texto **"Validação bem-sucedida"**, o resumo consolidado de custos (preço por DTU/mês) e as configurações de hardware são expostos.

![Passo 16 - Validação Bem-Sucedida e Resumo Financeiro](images/16.png)

* O instrutor revisou os dados e clicou no botão **"Criar"** no canto inferior esquerdo para disparar o deploy.

![Passo 17 - Clique no Botão de Criação](images/17.png)

### 9. Monitoramento e Finalização da Implantação
* O portal redireciona para a interface do *Azure Resource Manager (ARM)* mostrando o progresso em tempo real através da mensagem **"A implantação está em andamento"**.

![Passo 18 - Início do Processo de Implantação](images/18.png)

* Elementos como o Grupo de Recursos, o Servidor Lógico SQL e o Banco de Dados são criados sucessivamente pela esteira automatizada.

![Passo 19 - Recursos Sendo Criados em Tempo Real](images/19.png)
![Passo 20 - Servidor Lógico Concluído e Banco em Criação](images/20.png)

* Em poucos minutos, a tela atualiza com a mensagem de sucesso **"Sua implantação está concluída"**, liberando o botão azul **"Ir para o recurso"** para acessar o painel de controle do banco `contatos`.

![Passo 21 - Implantação Totalmente Concluída](images/21.png)

---

## 💡 Dicas de Arquitetura e Boas Práticas

1. **🔒 Transição de Conectividade Pós-Deploy:** Como o banco foi provisionado com o método de conectividade "Sem acesso" na aba de Redes por segurança, para conseguir conectar sua aplicação local (ex: via Entity Framework no ASP.NET MVC), você obrigatoriamente precisará:
   * Acessar o recurso do Servidor SQL no portal.
   * Navegar até o menu lateral **Segurança > Redes**.
   * Alterar o acesso para *Redes selecionadas* ou *Pontos de extremidade públicos*.
   * Clicar na opção **"Adicionar o endereço IPv4 do cliente atual"** para que a Azure libere a porta `1433` especificamente para o IP da sua rede local.
2. **🧹 Limpeza de Laboratório:** Ao concluir os testes do seu projeto MVC, lembre-se de excluir o Grupo de Recursos `sistemamvc`. Isso removerá o servidor e o banco de dados simultaneamente, garantindo o encerramento completo de cobranças na sua conta.

