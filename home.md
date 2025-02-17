
## 1 - Bem vindo ao Curso Domine o Elastic Stack em 15 dias

![Domine o Elastic Stack Total Ambientação - Apresentação do Treinamento](https://github.com/user-attachments/assets/8b07467b-a0ee-4943-8859-af9d6b9598a4)

Nota: Para que você possa navegar no nosso Mapa Mental. Você deve fazer o download do arquivo, podendo dessa forma movimentar-se dentro da estrutura do arquivo.

## 1.1 Visão Geral

![Elastic_Stack_Total_ Ementa_Treinamento](https://github.com/user-attachments/assets/5fe2aee9-21bb-4b10-a080-020073317f8c)

## 2 - Preparando o ambiente

A proposta do nosso curso é oferecer a oportunidade de lidarmos com o máximo de conceitos que nos auxiliem durante a execução dos laboratórios. Conhecimentos básicos são necessários em todas as áreas do saber. Existem alguns requisitos de infraestrutura que serão essenciais para o desenvolvimento das atividades. Em qualquer cenário, os laboratórios serão realizados em terminal Linux

## 3 - Sistema Operacional: Windows

Considerando que você possui certa experiência com o sistema operacional Windows, será possível instalar, no Windows, uma máquina virtual (software instalado em um computador físico, com o objetivo de permitir a instalação de sistemas operacionais e aplicativos diversos, como se estivesse em uma máquina física. Lembre-se: a máquina virtual é, literalmente, uma abstração do mundo real).

## 4 - Ambiente Windows: Pré-requisitos

Programa de acesso SSH instalado no sistema operacional (emulador de terminal para Windows)

• Como sugestão, propomos a utilização do MobaXterm, um ambiente em estágio avançado, amplamente utilizado por desenvolvedores e administradores de sistemas. Ele cobre os seguintes protocolos: SSH, SFTP, FTP, RDP e VNC.

• [Versão gratuita do MobaXterm](https://mobaxterm.mobatek.net/download.html)

## 5 - Máquina Virtual (Ex: Virtual Box)

• 5.1 Download da VM: [Oracle VirtualBox](https://www.oracle.com/br/virtualization/technologies/vm/downloads/virtualbox-downloads.html)
• 5.2 [Downloads adicionais](https://www.virtualbox.org/wiki/Downloads)

Nota: Caso opte pelo download do VirtualBox diretamente no site da Oracle, também estará disponível a versão Oracle VirtualBox Extension Pack - 7.x.x.x.vbox-extpack.

## 6 - Imagem ISO

A imagem ISO é um arquivo que contém uma réplica exata de um sistema operacional, conforme os padrões de mercado. Entenda a expressão “um” literalmente como qualquer sistema operacional. Para nosso curso, utilizaremos o Ubuntu.

• 6.1 - Versão Linux (Ubuntu 20.04 LTS, por exemplo) ou superior
• 6.2 - [Download do Ubuntu](https://ubuntu.com/download)
• 6.3 - 8 núcleos de CPU
• 6.4 - 16 GB de RAM
• 6.5 - 100 GB de disco

Nota:

Muitos profissionais preferem um ambiente desktop para execução de suas atividades. A preparação do ambiente fica a critério da preferência do profissional. Para a utilização da máquina virtual em ambiente desktop, será necessário um conhecimento considerável, incluindo a instalação do Linux através de uma imagem ISO."

## 7 -  Ambiente Linux - Cloud: Pré-requisitos

Considerando sua experiência com o sistema operacional Linux (ambiente em cloud), todos os laboratórios poderão ser executados via acesso SSH, desde que você tenha acesso aos seguintes recursos:

• 7.1 - Versão Linux (Ubuntu 20.04 LTS, por exemplo) ou superior
• 7.2 - [Download do Ubuntu](https://ubuntu.com/download)
• 7.3 - 8 núcleos de CPU
• 7.4 - 16 GB de RAM
• 7.5 - 100 GB de disco
• 7.6 - Espaço livre em disco conforme o tamanho da heap size e o volume de dados a serem armazenados

## 8 - Conexão SSH / Acesso via IP 

• 8.1 - O endereço IP é o endereço da máquina remota; para nosso caso, será feito via SSH (Secure Shell), também chamado de “host” ou “servidor”.
• 8.2 - O endereço IP será fornecido durante o curso.
• 8.3 - Endereço de porta: utilizaremos sempre a porta 22.
• 8.4 - Usuário: root
• 8.5 - Senha: <acesso ao servidor>

Exemplo:
• Endereço IP: 192.168.1.1
• Porta: 22
• Login: root
• Senha: 12345678

## 9 - Exemplo de conexão SSH - MobaXterm

![image](https://github.com/user-attachments/assets/51801f21-4ba6-48e7-b082-0d67e554489a)

A fim de proporcionar uma visão simplificada da arquitetura de acesso ao ambiente Linux, segue uma visão da arquitetura básica

## 10 - Cenário de ambiente Linux:

![image](https://github.com/user-attachments/assets/ecabaf2f-46b5-4388-bb04-3195569cb6d8)

Nota:
Como podemos perceber, o acesso ao ambiente Linux em cloud exige uma série de passos, considerando a preparação do ambiente.

Quaisquer dúvidas em relação aos pré-requisitos de hardware podem ser esclarecidas diretamente no site da Elastic, através do seguinte endereço:
[Pré-requisitos de hardware - Elastic](https://www.elastic.co/guide/en