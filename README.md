# Simulando um Malware de Captura de Dados Simples em Python e Aprendendo a se Proteger

Este projeto tem como objetivo estudar e compreender o funcionamento de dois tipos de malware: **Ransomware** e **Keylogger**, utilizando a linguagem Python para realizar simulações em um ambiente controlado e com fins educacionais.

Malware (_malicious software_) é qualquer programa ou código desenvolvido intencionalmente com uma finalidade prejudicial, como causar danos, roubar informações, espionar usuários ou comprometer sistemas computacionais. Diferentemente de um erro de programação, o malware é criado com o propósito de executar ações maliciosas.

Durante o projeto, serão explorados dois tipos de malware:

-   **Ransomware:** malware que sequestra arquivos ou até mesmo sistemas inteiros, impedindo o acesso aos dados da vítima e exigindo um pagamento (resgate) para supostamente restaurar o acesso.
-   **Keylogger:** programa capaz de registrar as teclas pressionadas pelo usuário, armazenando as informações digitadas em um arquivo de texto. Em ataques reais, esses dados podem ser enviados a terceiros sem o conhecimento ou consentimento da vítima.

Essas ameaças podem se infiltrar em sistemas por meio de técnicas de engenharia social, como anexos falsos em e-mails, links maldosos compartilhados em redes sociais e arquivos aparentemente inofensivos que escondem scripts maliciosos.

Para o desenvolvimento dos scripts em Python e a realização dos experimentos, foi utilizado o **Visual Studio Code (VS Code)** como ambiente de desenvolvimento.

## Teste 1 – Ransomware Simulado

### 1.1 Funcionamento do Ransomware

O primeiro experimento tem como objetivo compreender, na prática, como funciona um Ransomware e como ele pode impedir o acesso aos arquivos de um usuário.

A lógica de funcionamento desse tipo de malware pode ser dividida em algumas etapas:

1.  **Localização dos arquivos:** o programa identifica os arquivos que serão afetados dentro de um determinado diretório.
2.  **Criptografia:** os arquivos selecionados passam por um processo de criptografia, utilizando uma chave específica.
3.  **Bloqueio do acesso:** após a criptografia, o conteúdo original dos arquivos não pode mais ser acessado normalmente sem a chave adequada.
4.  **Mensagem de resgate:** por fim, é apresentada uma mensagem informando que os arquivos foram criptografados e exigindo um pagamento para supostamente recuperar o acesso.

Neste experimento, a proposta é reproduzir esse comportamento de maneira controlada, utilizando arquivos de teste e uma chave de criptografia gerada para a simulação.

### 1.2 Preparação do Ambiente de Testes

Primeiramente, foi criada uma pasta principal chamada `Malware`, que servirá para organizar os arquivos e scripts utilizados durante o projeto.

Dentro dela, foi criada uma segunda pasta chamada `teste-files`, contendo dois arquivos de texto:

-   `senha.txt`
-   `dados-confidenciais.txt`

Esses arquivos representam os dados de um possível usuário alvo durante a simulação. É importante destacar que ambos contêm apenas informações fictícias, sem qualquer dado pessoal ou comprometedor.

### 1.3 Instalação das Bibliotecas

Para realizar o processo de criptografia, foi utilizada a biblioteca **Cryptography**, especificamente o módulo Fernet, que oferece recursos de criptografia simétrica.

A instalação foi realizada pelo terminal integrado do VS Code, utilizando o seguinte comando:

bash

```
python -m pip install cryptography

```

Após a instalação da biblioteca e a preparação dos arquivos de teste, o ambiente ficou pronto para a criação do script.

### 1.4 Desenvolvimento do Script

Após preparar o ambiente e instalar a biblioteca necessária, foi criado o script `ransomware.py`, responsável por realizar a simulação do processo de criptografia dos arquivos.

A seguir, estão descritas as principais partes do código e suas respectivas funcionalidades.

**1. Importação dos módulos**

Inicialmente, foram importados dois módulos:

-   `cryptography.fernet`: módulo da biblioteca externa Cryptography, responsável por fornecer os recursos de criptografia e descriptografia dos dados.
-   `os`: módulo pertencente à biblioteca padrão do Python (_Standard Library_), utilizado para interagir com o sistema operacional, permitindo navegar pelos diretórios e identificar arquivos.

[!Importação dos módulos](./images/importacao-modulo.png)

**2. Geração da chave de criptografia**

A primeira função é responsável por gerar uma chave de criptografia única, utilizada para transformar os dados originais em dados criptografados e posteriormente permitir sua recuperação.

Essa chave é armazenada em um arquivo chamado `chave.key`, sendo essencial para o processo de descriptografia. Sem ela, não é possível recuperar os arquivos por meio do procedimento utilizado no experimento.

[!Geração da chave](./images/gerar-chave.png)

**3. Carregamento da chave**

A segunda função tem como objetivo carregar a chave armazenada no arquivo `chave.key`.

Esse procedimento permite disponibilizar a chave para as operações de criptografia e descriptografia realizadas durante o experimento.

[!Carregamento da chave](./images/carregamento-chave.png)

**4. Criptografia dos arquivos**

Nesta etapa, é apresentada a função responsável pelo processo de criptografia de um arquivo individual.

De maneira geral, o processo consiste em realizar a leitura do conteúdo original, aplicar a criptografia e substituir o conteúdo anterior pelos dados criptografados.

Como resultado, ao tentar abrir o arquivo normalmente, seu conteúdo não poderá mais ser interpretado como texto original.

[!Criptografia dos arquivos](./images/criptografar-arquivo.png)

**5. Identificação dos arquivos**

Esta parte do código é responsável por identificar os arquivos presentes no diretório utilizado durante o experimento.

Também existem condições para excluir determinados arquivos da operação, como o próprio script e o arquivo da chave, evitando que sejam afetados durante a simulação.

[!Identificação dos arquivos](./images/encontrar-arquivo.png)

**6. Criação da mensagem de resgate**

Nesta etapa, é criada uma mensagem de resgate, informando que os arquivos foram criptografados e apresentando as condições exigidas para a suposta recuperação do acesso.

Essa mensagem representa uma característica comum dos ataques de Ransomware, nos quais os criminosos utilizam notificações para exigir pagamentos das vítimas.

[!Criação da mensagem de resgate](./images/mensagem-resgate.png)

**7. Função principal (Main)**

A função principal é responsável por organizar a execução das etapas do programa.

Ela centraliza o fluxo de execução do experimento, coordenando as operações necessárias para realizar a simulação.

Ao final do código, também é utilizada uma condição que verifica se o script está sendo executado diretamente. Caso esteja, a função principal é chamada para iniciar o programa.

[!Função principal(Main)](./images/funcao-main.png)

**Execução do script**

Para executar o script pelo terminal integrado do VS Code, foi utilizado o seguinte comando:

bash

```
python .\ransomware.py

```

Após a execução, foi possível observar os resultados da simulação: os arquivos de teste passaram pelo processo de criptografia, o arquivo `chave.key` foi gerado e a mensagem de resgate foi criada.

[!Execução do scrip](./images/pasta-malware-pos-scrip.png)

### 1.5 Processo de Descriptografia

Após realizar a criptografia dos arquivos, a próxima etapa consiste em desenvolver um segundo script, chamado `decrypt.py`, responsável por reverter o processo realizado pelo `ransomware.py`.

O objetivo desse script é utilizar a chave de criptografia gerada anteriormente para restaurar os arquivos ao seu formato original, permitindo novamente o acesso ao seu conteúdo.

**1. Carregamento da chave**

A primeira função é responsável por carregar a chave armazenada no arquivo `chave.key`.

Essa etapa é fundamental, pois a mesma chave utilizada durante a criptografia será necessária para realizar a descriptografia dos arquivos.

[!Carregamento da chave](./images/carregar-chave-decrip.png)

**2. Processo de descriptografia**

Nesta etapa, o script realiza a leitura do conteúdo criptografado e utiliza a função de descriptografia da Fernet para recuperar os dados originais.

Após a recuperação, o conteúdo restaurado é gravado novamente no arquivo correspondente, permitindo que ele volte a ser aberto normalmente.

[!Processo de descriptografia](./images/descriptografar.png)

**3. Identificação dos arquivos**

Assim como no script anterior, é necessário identificar os arquivos que passaram pelo processo de criptografia.

Por isso, o mesmo código do scrip anterior, é repetido nessa etapa.

**4. Função principal (Main)**

A função `main()` possui o mesmo funcionamento apresentado anteriormente, sendo responsável por organizar e executar as etapas do script na sequência correta.

Ao final do código, é utilizada a mesma condição da etapa de criptografia que verifica se o script está sendo executado diretamente. 

[!Função principal(Main)](./images/main-funcao.png)


**Execução do script**

Para executar o script pelo terminal integrado do VS Code, foi utilizado o seguinte comando:

bash

```
python .\decrypt.py

```

Após a execução, os arquivos que haviam sido criptografados passaram pelo processo de descriptografia, recuperando seu conteúdo original e permitindo novamente o acesso às informações.

## Teste 2 – Keylogger Simulado

### 2.1 Funcionamento do Keylogger

O segundo experimento tem como objetivo compreender o funcionamento de um Keylogger e como esse tipo de programa pode registrar as teclas pressionadas durante a utilização de um computador.

A proposta inicial é desenvolver uma simulação educacional utilizando Python, na qual as teclas digitadas voluntariamente em um ambiente de teste são registradas em um arquivo de texto (`.txt`).

Em um cenário real de ataque, um Keylogger pode permanecer em execução em segundo plano, registrando as informações digitadas pelo usuário sem seu conhecimento. Dependendo de sua implementação, esses registros podem ser utilizados para obter informações sensíveis, como senhas e dados pessoais.

Neste projeto, o funcionamento será estudado de maneira controlada, utilizando entradas de teste e sem monitoramento oculto de usuários.

### 2.2 Instalação da Biblioteca

Antes de iniciar o desenvolvimento do script, foi necessária a instalação da biblioteca **pynput**, que oferece recursos para interação com dispositivos de entrada, como teclado e mouse.

A instalação foi realizada pelo terminal integrado do Visual Studio Code, utilizando o seguinte comando:

bash

```
python -m pip install pynput

```

Após a instalação, o ambiente ficou preparado para o desenvolvimento do experimento.

### 2.3 Desenvolvimento do Script

O desenvolvimento do script começa com a importação da biblioteca `pynput`, responsável por fornecer os recursos necessários para trabalhar com eventos de teclado em Python.

**1. Importação da biblioteca**

A primeira linha do script importa o módulo responsável pelo monitoramento dos eventos de teclado. Quando uma tecla é pressionada, esse evento pode ser identificado e tratado por uma função específica do código.

[!Importação da biblioteca](./images/import-mod.png)

**2. Definição das teclas ignoradas**

Em seguida, foi criada uma lista contendo as teclas que serão ignoradas durante o registro no arquivo `log.txt`.

Essa lista permite definir quais entradas não devem fazer parte do registro, evitando armazenar determinadas teclas durante o experimento.

[!Definição das teclas ignoradas](./images/key-ignorar.png)

**3. Função de tratamento das teclas (****`on_press`****)**

A função `on_press(key)` é responsável por tratar os eventos de teclado recebidos.

Ela identifica o tipo de tecla pressionada e define como cada evento será representado no registro.

Teclas convencionais, como letras e números, possuem caracteres associados e podem ser representadas normalmente. Já teclas especiais, como Enter e Espaço, possuem representações próprias, exigindo um tratamento específico para diferenciá-las.

[!Função de tratamento das teclas](./images/on-press.png)

**4. Execução contínua do script**

A última parte do código mantém o programa em execução, permitindo que os eventos de teclado sejam processados continuamente até que sua execução seja interrompida manualmente.

[!Execução contínua do script](./images/listener.png)

### 2.4 Execução em Segundo Plano

Nesta etapa, foi estudada uma forma de executar scripts Python no Windows sem abrir uma janela de terminal visível.

Para isso, foi utilizada a extensão `.pyw`, que permite executar scripts Python sem exibir a janela do console quando iniciados pelo interpretador associado a essa extensão.

Inicialmente, o arquivo `keylogger.py` teve sua extensão alterada para `keylogger.pyw`.

A alteração foi realizada pelo terminal integrado do VS Code utilizando o seguinte comando:

powershell

```
ren .\keylogger.py .\keylogger.pyw

```

Dessa forma, foi possível observar como a extensão `.pyw` modifica a maneira como um script Python é iniciado no Windows, dispensando a exibição do console.

[!Execução em segundo plano](./images/de-py-para-pyw.png)


### 2.5 Envio de Registros por E-mail

Nesta etapa, foi desenvolvido um novo script de Keylogger, criado do zero, com uma proposta diferente dos experimentos anteriores.

A ideia era permitir que, além de registrar as informações em um arquivo `.txt`, o programa também pudesse encaminhar esses registros por e-mail.

Em um cenário de ataque real, esse comportamento poderia permitir que um invasor recebesse informações coletadas remotamente, mesmo sem manter acesso direto ao computador comprometido.

**1. Importação dos módulos**

Inicialmente, foram realizadas as importações dos módulos necessários para o funcionamento do script:

-   `smtplib`: responsável pela comunicação com servidores de e-mail por meio do protocolo SMTP.
-   `email.mime.text`: utilizado para estruturar o conteúdo das mensagens em formato de texto.
-   `threading`: módulo utilizado para trabalhar com tarefas executadas em intervalos de tempo.

[!Importação dos módulos](./images/import-library.png)




**2. Configurações de e-mail**

Nesta parte do código, são definidas as configurações relacionadas ao envio das mensagens, incluindo o endereço de e-mail remetente e o destinatário.

Essas informações determinam a origem e o destino das mensagens durante a comunicação por e-mail.

[!Configurações de e-mail](./images/email-config.png)

**3. Função de envio de e-mail**

Em seguida, é definida a função responsável pelo envio das mensagens.

Sua finalidade é organizar o conteúdo que será enviado e realizar a comunicação com o serviço de e-mail configurado.

[!Função de envio de e-mail](./images/envio-email.png)

**4. Agendamento do envio**

Próximo ao final do script, foi implementada uma função utilizando o módulo `threading`, responsável por programar a execução periódica de uma tarefa.

No experimento, o intervalo definido foi de 60 segundos, permitindo estudar como tarefas podem ser agendadas para ocorrer repetidamente.

[!Agendamento do envio](./images/agendamento.png)

**5. Função de tratamento das teclas (****`on_press`****)**

A função `on_press(key)` mantém o mesmo conceito apresentado no Keylogger anterior, sendo responsável por identificar e tratar os eventos de teclado.

Sua finalidade é interpretar as teclas pressionadas e definir como cada uma será representada nos registros.

[!Função de tratamento das teclas](./images/on-press-2.png)

**6. Execução contínua do script**

A última função do código possui o mesmo propósito da apresentada no primeiro script de Keylogger, mantendo o programa em execução contínua para que os eventos sejam processados enquanto ele estiver ativo, até que sua execução seja interrompida manualmente.

[!Execução contínua do scrip](./images/listener-2.png)

**Execução dos scripts**
Durante os experimentos, foram desenvolvidas duas versões de Keylogger, cada uma com um comportamento diferente.

Na primeira versão, ao executar o script, o programa passa a identificar as teclas pressionadas e registrar as informações em um arquivo de texto chamado `log.txt`. Dessa forma, todo o conteúdo registrado fica armazenado localmente no computador, podendo ser consultado posteriormente.

Na segunda versão, foi desenvolvido um novo script que utiliza configurações de e-mail definidas diretamente no código. Sua proposta é encaminhar informações por e-mail, utilizando um endereço de destinatário previamente configurado.

## Conclusão e como podemos nos proteger?
Após compreender o funcionamento do Ransomware e do Keylogger, também é importante conhecer as principais medidas de segurança utilizadas para identificar, bloquear e prevenir esse tipo de ameaça.

**1. Antivírus e ferramentas de proteção**

Manter um antivírus atualizado é uma das principais formas de proteção contra malwares. Ferramentas modernas não dependem apenas da identificação de arquivos maliciosos já conhecidos, mas também podem analisar o comportamento dos programas em execução, identificando atividades suspeitas.

Algumas soluções utilizam inteligência artificial e técnicas de _Machine Learning_ para identificar padrões anormais e auxiliar na detecção de possíveis ameaças.

**2. Firewall**

O firewall é responsável por monitorar e controlar o tráfego de dados que entra e sai do computador, permitindo ou bloqueando conexões de acordo com regras de segurança estabelecidas.

Uma configuração adequada pode ajudar a impedir comunicações não autorizadas, dificultando, por exemplo, que um Keylogger envie informações coletadas para um servidor ou serviço externo.

**3. Detecção baseada em comportamento**

Outra forma importante de proteção é a análise do comportamento dos programas.

Em vez de considerar apenas o nome ou a origem de um arquivo, ferramentas de segurança podem observar suas atividades dentro do sistema.

Por exemplo, um programa que começa a acessar e criptografar diversos arquivos em sequência pode apresentar um comportamento semelhante ao de um Ransomware, fazendo com que o sistema de proteção identifique a atividade como suspeita e tome medidas para bloqueá-la.

Da mesma forma, programas que tentam monitorar entradas do teclado ou estabelecer comunicações não autorizadas podem ser identificados como possíveis ameaças.

**4. Conscientização e cuidado do usuário**

Mesmo com ferramentas modernas de proteção, a atenção do usuário continua sendo fundamental.

Muitos malwares utilizam técnicas de engenharia social para se disfarçar de arquivos, programas, links ou mensagens aparentemente inofensivas, tentando convencer o usuário a executá-los ou acessá-los.

Por isso, é importante evitar abrir anexos de e-mails desconhecidos, acessar links suspeitos e executar arquivos de origem duvidosa.

### Considerações finais

A realização deste projeto permitiu compreender, por meio de simulações em Python, o funcionamento de dois tipos de malware e algumas das técnicas utilizadas para comprometer sistemas e obter informações.

Os experimentos também demonstraram que a segurança da informação não depende de apenas uma ferramenta, mas da combinação de diferentes mecanismos de proteção, como antivírus, firewalls, detecção baseada em comportamento e conscientização dos usuários.

Dessa forma, compreender como essas ameaças funcionam é essencial não apenas para identificar possíveis ataques, mas também para desenvolver hábitos mais seguros e prevenir o comprometimento de dados e sistemas.



