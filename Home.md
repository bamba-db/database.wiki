**BiotecMar**

O projeto está inserido em um contexto mais geral cujo objetivo é estudar a biodiversidade marinha, através do projeto BiotecMar(Meirelles et al., 2015). O projeto aborda um problema de gerenciamento de dados coletados pelo BiotecMar e gerados a partir de análises realizadas sobre estes. Os processos do projeto envolvem desde a concepção de bancos de dados que permitam armazenar tais dados, até a implementação de rotinas que garantam a qualidade dos mesmos. Através de uma aplicação web uma massa de dados contidos em planilhas são importados e armazenados em um Banco de dados Relacional. A partir desta importação e armazenamento é possível efetuar buscas pontuais, demonstrar estatísticas e obter uma visualização Geográfica através de mapas.

O sistema está integrado ao repositório de dados GBIF (Edwards, 2000), através de uma API via serviço RESTful onde é possível importar informações de datasets de diversas categorias de dados e seus metadados que seguem padrões como o Darwin Core (Wieczorek et al., 2012), EML (Fegraus etal., 2005).

**Cadastro Dataset**

O sistema possui uma tela de cadastro de datasets com o objetivo de permitir a importação de dados registrados no repositório do GBIF. Neste cadastro a informação principal é o UUID do dataset registrado no GBIF.

O acesso à tela deste cadastro é simples, basta o usuário navegar pelo menu e clicar em Cadastros e subsequentemente clicar em Cadastro Dataset. Após esta ação uma tabela simples com apenas duas colunas são apresentadas ao usuário. A primeira coluna é o UUID (obrigatório) e a segunda coluna é a Descrição.

O UUID é muito importante para registro do sistema, pois através dele a API do GBIF (http://api.gbif.org/v1/dataset/) retorna todos os dados do dataset no formato JSON com informações de localização dos metadados. Já a descrição é apenas um campo para o usuário efetuar sua própria descrição do Dataset em questão, vale ressaltar que este campo não possui obrigatoriedade.

Caso o UUID ou a descrição estejam incorretos é possível editá-los apenas com um clique. Com isso o sistema habilita e salva o mesmo no banco de dados no evento blur do campo (ao sair do foco do campo). Já para adicionar um novo Dataset, basta clicar no botão + na parte superior direita da tabela e então o sistema apresentará os dois campos vazios na primeira linha da tabela para digitação.

Nesta mesma tela um outro botão chamado Processar Importação é apresentado com a função de percorrer todos os Datasets cadastrados e efetuar ou não sua importação dependendo da situação do mesmo. Todo este fluxo será explicado na seção posterior.

**Importação dos Datasets**

A importação dos Datasets se inicia ao clicar no botão Processar Importação. A partir desta ação o sistema verifica os Datasets armazenados no banco de dados e pra cada Dataset recuperado uma rotina de verificação / importação é executada.

Rotina de importação

Para executar a rotina de importação, basta a passagem do parâmetro UUID que fará acesso à API do GBIF (ver API do GBIF) e como retorno apresenta uma estrutura de dados em formato orientado à objeto chamado Dataset com os dados organizados. Com o Dataset recuperado o sistema verifica se já existe algum registro de Dataset no banco de dados para o UUID passado, e se caso exista o sistema verifica se a data de publicação do Dataset recuperado pela API é superior à data de publicação do registro no banco. Sendo a data superior, a rotina continua com o processo de importação, porém se for igual ou anterior à data do Dataset gravado no banco de dados, então o sistema simplesmente passa para o final da rotina e assim não executa nenhum passo de importação. Ou seja o sistema só faz uma importação se o Dataset do UUID passado for uma versão mais atualizada em comparação com a versão gravado no banco de dados.

Se o sistema verificar que o Dataset não existe ou está desatualizado então o sistema continua com a importação criando um novo Dataset no banco e o próximo passo é converter todos os dados do Dataset recuperados pela API para dados da tabela biotecmar.dataset do banco de dados.

Os seguintes dados são recuperados da API do GBIF:

        abbreviation varchar(255),
        additionalInfo varchar(255),
        alias varchar(255),
        created timestamp,
        create_by varchar(255),
        data_alt timestamp,
        deleted timestamp,
        descricao varchar(255),
        description varchar(255),
        duplicate_of_dataset_key varchar(255),
        external_ bool,
        geographic_coverage_desc varchar(255),
        homepage varchar(255),
        installation_key varchar(255),
        language_ varchar(255),
        modified timestamp,
        modified_by varchar(255),
        num_constituents int4,
        parent_dataset_key varchar(255),
        project varchar(255),
        pub_date timestamp,
        publishing_organization_key varchar(255),
        purpose varchar(255),
        rights varchar(255),
        sub_type varchar(255),
        title varchar(255),
        type_ varchar(255),
        uuid varchar(255),

E para cada Dataset existe uma lista de contatos que possui a seguinte estrutura:

        city varchar(255),
        country varchar(255),
        created timestamp,
        createdBy varchar(255),
        description varchar(255),
        firstName varchar(255),
        key_ int4,
        lastName varchar(255),
        modified timestamp,
        modifiedBy varchar(255),
        organization varchar(255),
        postalCode varchar(255),
        primary_ bool,
        province varchar(255),
        type_ varchar(255);

Cada contato possui a representação de seu relacionamento com o Dataset através da descrição da coluna type_. E por motivos de normalização, cada contato possui outras tabelas associadas à ele (listas) com estruturas simples:

biotecmar.email
biotecmar.endereco
biotecmar.pagina_contato
biotecmar.posicao_contato
biotecmar.telefone

Com a estrutura do Dataset montado, então o sistema grava os dados convertidos para atualização ou criação do Dataset no banco de dados. 

Sendo o Dataset gravado, o sistema passa para a parte de importação de amostras e análises do Dataset recuperado pela API. Para iniciar esta etapa é preciso efetuar uma busca dentro do objeto da API, onde o objetivo é encontrar a URL de download do arquivo que possui os metadados e também as ocorrências no formato Darwin Core. Isto é possível através da lista de endpoints encontrados dentro do Dataset (API). Dentre os endpoints, há um que representa a URL de download necessária, que é selecionado pelo tipo (DWC_ARCHIVE).

Uma vez que a aplicação encontra a URL, o mesmo efetua o download do arquivo que possui o formato de compactação .zip. Este arquivo é armazenado em um diretório temporário, que é configurado por meio de um arquivo de propriedades na aplicação. Neste diretório a aplicação descompacta o .zip, que por sua vez possui os seguintes arquivos: eml.xml, meta.xml e occurence.txt. Os arquivos em.xml e meta.xml possui metadados que correspondem ao Dataset, porém esses dados já foram gravados através da conversão das informações oriundas da API, sendo assim não é necessário efetuar a leitura destes arquivos. No entanto, o arquivo occurrence.txt é imprescindível para importação das análises e amostras.

Para efetuar a leitura do arquivo occurrence.txt, o sistema mais uma vez faz uso da API do GBIF utilizando o seguinte recurso: ArchiveFactory.openArchive(“new File(‘<arquivo>’”). Este método retorna um objeto mapeado pela API chamado Archive e a partir dele fica mais fácil obter os registros de cada linha do arquivo occurrence.txt.

A partir do objeto Archive a aplicação faz a montagem de todas amostras e também análises. Conceitualmente uma amostra será criada a partir do agrupamento das informações: eventDate, minimumDepthInMeters, decimalLongitude, decimalLatitude. A cada agrupamento com estas informações, um registro de amostra é inserido no banco de dados (biotecmar.sample). E para cada amostra são associadas análises que fazem relação com cada registro do arquivo de ocorrências, ou seja, cada linha do arquivo representa uma análise.

A tabela no banco de dados que representa a análise faz referência à uma outra tabela que armazena os dados relativos à taxonomia da ocorrência. Na tabela de taxonomia (biotecmar.taxon) pode-se encontrar os seguintes dados:

class;
family;
genus;
infraspecificepithet;
kingdom;
order;
phylum;
scientificname;
species;
taxonrank;
private String taxonkey;	

Todos estes dados estão no arquivo de ocorrências respeitando o padrão darwin core. 

Os dados na tabela de taxonomia só grava registros ainda desconhecidos pelo banco de dados, caso já exista algum registro de informações taxonômicas com a mesma estrutura do que está sendo importando, então o sistema para manter uma integridade referencial, grava o registro de análise referenciando a Taxonomia encontrado no banco de dados. Este tipo de implementação evita a duplicação de dados e possibilita efetuar estatísticas a partir dos dados taxonômicos em uma futura implementação.
Finalizada a importação de amostras, análises e dados taxonômicos então o sistema processa a gravação no banco de dados e por fim apaga os arquivos temporários utilizados para gravação, pois não será mais necessário nenhuma leitura. Neste momento os dados se encontram persistidos no banco de dados de forma relacional e normalizada.

**API do Gbif**

A API GBIF oferece registro, descoberta e serviços de acesso e de informação. Esta API é um serviço RESTful API baseada no formato JSON. A URL de base utilização é:
http://api.gbif.org/v1/. API é dividida em seções lógicas, são elas:

Registro
Espécie
Ocorrência
Mapas
Notícias

Para este projeto o foco inicial está em explorar as ocorrências, então apenas a seção Ocorrência está sendo utilizada para importação. Sendo assim a API disponibiliza um acesso às informações de ocorrências indexadas pelo GBIF e permite buscas e downloads em larga escala.

**GBIF Registry**

Com o objetivo de pesquisa e estruturação do projeto no que tange à importação de datasets de ocorrência, uma análise foi efetuada no reposítório do Github do projeto  GBIF Registry (https://github.com/gbif/registry). Com análise deste projeto foi possível fazer o levantamento de algumas dependências gerenciadas pelo Maven, que poderiam ser muito úteis para a construção da camada cliente do serviço RESTful oferecido pelo GBIF. As dependências usadas para consumir o serviço e estruturar os dados da importação baseados na estrutura do GBIF Registry são:

gbif-api:
groupId: org.gbif
artifactId: gbif-api
version: 0.38
gbif-common-ws
groupId: org.gbif
artifactId: gbif-api
version: 0.31
gbif-common-service
groupId: org.gbif
artifactId: gbif-common-service
version: 0.16
dwca-reader	
groupId: org.gbif
artifactId: dwca-reader
version: 1.18

Para utilizar o serviço RESTful recuperando os dados de ocorrência basta passar por parâmetro o UUID do dataset na URL: http://api.gbif.org/v1/dataset/. Exemplo: http://api.gbif.org/v1/dataset/45adf020-a40b-4530-bbc0-0242daa4bd6c

**Tecnologias**

O projeto foi implementado utilizando a linguagem de programação Java e faz utilização de alguns frameworks que são responsáveis por assumir o controle de diversos procedimentos. 

Frameworks:
JSF (Java Server Faces).
Primefaces.
Spring Security.
Hibernate.
GBIF API.
EJB (Enterprise Java Beans).
Banco de dados:
PostgreSQL.
Especificações Java:
JEE (Java Enterprise Edition).
JPA (Java Persistence API) .
Ferramentas:
Maven.
Eclipse IDE.
Servidor de aplicação:
Jboss AS 7.1.1.
Versionamento:
Git (Github).




