<h2>Objetivo</h2>
Este tutorial tem o objetivo de apresentar as tecnologias e experimentos teóricos e práticos desenvolvidos no projeto 4. Para isso utiliza o tutorial da implementação de um cliente bittorrent disponível em [github allen-torrent](https://github.com/allenkim67/allen-torrent/tree/d4065b4875b64644841b37cf004decdf0a648faa). E Realiza experimentação com o cliente Bittorrent desenvolvido em NodeJS, seguindo a estrutura de conexão, anuncio e resposta do [Bittorrent](http://www.bittorrent.org/beps/bep_0015.html) de um rastreador UDP.

**Links**
*  [Código-fote_do_projeto](https://gitlab.com/antoniotavarespereira/ad-si-2018-1-p4)
*  [Tutorial_Git-Lab](https://gitlab.com/antoniotavarespereira/ad-si-2018-1-p4/wikis/Tutorial)

<h3>1. Introdução</h3>
A arquitetura P2P(*Peer to peer*) que em português sanguifica ponto a ponto, é o modelo  pelo qual cada hub(nó) pode funcionar tanto como cliente como servidor. Dessa maneira, permite o compartilhamento de dados e serviços em toda a rede que o *peer*(ponto) pertence.Por tanto a maneira de distribuição é totalmente descentralizada [Tanenbaum 2007].

Aplicações P2P empregam recursos de armazenamento, ciclos, conteúdos e presença humana.Desse forma, as aplicações P2P exploram recursos de forma distribuída por meio de usuários com objetivos comuns de compartilhamentos de conteúdos.(De Faria, 2013).

As redes P2P, também apresentam limitações com relação a colaboração entre seus participantes. O compartilhamento por meio de um rastreador UDP visa uma rede eficiente e escalável para clientes de uma rede P2P, além de ser possível a utilização de algorítimos para beneficiar todos os pontos conectados.(De Faria, 2010).

<h3>2. Tecnologias</h3>

*  JavaScript é uma linguagem de programação interpretada que implementada para o uso na Web, pode ser utilizada em diversos navegadores e permite a execução de scripts tanto do lado do cliente como do servidor utilizando a comunicação assíncrona [W3C](www.w3schools.com) .</p>


*  O Node.js é um ambiente de servidor de código aberto que pode ser executado em várias plataformas como Window, Linux, Mac OS, entre outros.O Node.js usa JavaScript no e emprega a programação assíncrona [Node Js](https://nodejs.org/en/docs/).</p>


*  BitTorrent: é um protocolo de compartilhamentos de arquivos de sistemas distribuídos. Uma de suas propriedades é obter partes dos arquivos simultaneamente. e obter simultaneamente os arquivos dos peers que estão conectados a mesma rede [Guide BitTorrent](https://nodejs.org/en/docs/) .</p>

*  UDP - User Datagram Protocol : Consiste no protocolo de passagem de mensagens que não possui sistemas de controle de congestionamento (RFC 5405_e_rfc768)[https://tools.ietf.org/html/rfc8085]

*  Socket.io: tecnologia que permite a comunicação bidirecional por canais [W3C](www.w3schools.com).


<h3>3. Preparação do ambiente</h3>
Neste projeto o sistema operacional aplicado foi o **Linux** e git instalado<br/>

1º - Faça a instalação do NodeJS
<pre><b>aptitude ou apt-get install node</b></pre>

2º - Faça a instalação do gerenciador de pacotes do NodeJS

<pre><b>apt-get install npm</b></pre>

3º - Faça o clone deste projeto:
<pre><b> git clone https://gitlab.com/antoniotavarespereira/ad-si-2018-1-p4/</b></pre>

4º - Faça a instalação do BitTorrent no diretório do projeto
<pre><b>npm install bittorrent</b></pre>

5º - Crie a pasta dos arquivos a serem anunciados
<pre><b> mkdir anuncios </b></pre>

6º - Entre na pasta torrential e crie o seu anuncio a partir do arquivo(no caso foi utilizado uma foto)
<pre><b>node torrential/torrential.js</b></pre>

7º Faça a instalação dos módulos  do cliente:
Caso prefira instalar os modulos a partir do pacotes padrão do projeto execute o comando abaixo. Caso queira instalar modulo por modulo, execute os demais comandos seguintes:

<pre><b>npm install </b></pre>
 
*  Faça a instalação do modulo para suportar os valores do Buffers
<pre>sudo npm install bignum</pre>

*  Neste caso, por a plataforma de teste ser o Ubuntu(para que não perca muito tempo igual a mim, por causa de uma biblioteca, graças a ajuda dos (Pltnorwich)[https://github.com/nodejs/node-gyp/issues/1136]) execute o comando abaixo:
<pre>sudo npm install --unsafe-perm bignum </pre>

*  faça a instalação dos módulos para o protocolo UDP
Neste caso foi empregado o dgram
<pre><b>npm install dgram</b></pre>

*  Faca a instalação do package.json
Neste caso foi empregado bencode, que se trata de uma especialização do JSON para este tipo de app.
<pre><b>npm install bencode</b></pre>

*  Instale o módulo  fs(*File Systen*) para manipulação dos arquivos
<pre><b>npm install fs</b></pre>

*  Instale o módulo para o padrão de mensagens via URL
<pre><b>npm install url</b></pre>

*  Instale o módulo para o tipo de mensagem (ao invés de String é utilizando Buffer)
<pre><b>npm install buffer</b></pre>

*  instale o arquivo para manipulação do buffer chamado crypto
<pre><b>npm install crypto</b></pre>

<h3>4. Experimentação</h3>

A visão geral do Bittorrent conforme ilustra a figura abaixo faz solicitações a um rastreador que em seguida responde a uma lista de peer, que por sua vez fornece o IP na lista de usuários que podem compartilhar seus arquivos anunciados.Outra etapa  e que após ter a lista de endereços da rede peers a partes dos arquivos desejados contidas nos demais peers podem ser baixadas simultaneamente sendo informado ao cliente a taxa de transferência que ocorre. 

Para a arquitetura em questão foi utilizado o protocolo UDP, haja a vista a arquitetura possuir mais de dois peers. tendo em vista, que para esse tipo de função a transferência por esta via ser mais rápida por não precisar de confirmação de recebimentos de pacotes De Faria(2010).

No diretório do projeto crie o arquivo de transferência:
<pre><b>torrent create ../anuncios/arquivos/basquete.jpg -o ../anuncios/basquete.torrent </b></pre>

Configure o rasteador do cliente
1º entre na pasta do torrential
<pre><b> cd torrential </b></pre>
2º incialize o rastreador
<pre> bittorrent-tracker --UDP </b></pre>
*  ao realizar esta inicialização, o tracker se encarrega de controlar os IDs dos peers 
*  neste projeto  --UDP é apenas a função UDP ativada no rastreador

* Inicialize  o cliente
<pre><b> node index.js </b></pre>

* Solicite  conexão ao rastreador seguindo o padrão: [Bittorrent](http://www.bittorrent.org/beps/bep_0015.html)

<pre> 0       64-bit integer  protocol_id     0x41727101980 // magic constant </pre> 

*  Obtenha a lista de anúncios do id desejado
<pre> 0       64-bit integer  protocol_id     0x41727101980 // magic constant </pre>
0       64-bit integer  connection_id </pre>

*  Solicite a ação desejada dos anuncios recebidos
<pre> 8       32-bit integer  action          1 // announce </pre>

*  realize o download do arquivo torrent:
<pre>56      64-bit integer  downloaded </pre>

Como o teste do codigo implementado foi feito apenas localmente, simulando 4 clientes, por meio da configuração do rastreador (tracker.js) de cada cliente.

<pre>function buildAnnounceReq(connId, torrent, port=8046) </pre>
*Sendo 8046 a porta do peer configurado.
Abaixo um exemplo lista de peers obtidos na rede:
![testeLoca](/uploads/dc8668860d0ca36f58ee969920a9153a/testeLoca.png)

<h3>6. Conclusão</h3>
O tutorial procurou apresentar a dinâmica do protocolo bittorrent a partir da implementação de um cliente. Foi possível refletir que o protocolo UDP é de fato um protocolo que não exigir controle de dados. Utilizar Buffer para os padrões de mensagens simplifica os comandos requisitados pelo protocolo. O rastreador pode ser utilizado para fornecer ID aos demais peers e pode possuir funções que mantenha o seu Hash sempre atualizado. Na implementação do cliente, é necessário o uso de bibliotecas que ajudam a processar e armazenar os dados. O bittorrent-tracker pode ser configurado apenas para função UDP, sendo satisfatório com o objetivo do projeto implementado.

<h3>Referências</h3>
Andrew S. Tanenbaum; Maarten van Steen - Distributed Systems:
Principles and Paradigms, Prentice-Hall, 2007, ISBN-10:
0132392275, ISBN-13: 9780132392273

ALLEN KIM - How to make your own bittorrent client Disponível em: https://allenkim67.github.io/programming/2016/05/04/how-to-make-your-own-bittorrent-client.html#about-this-guide>.  Acesso em 14 jul. 2018. 

BERNERS-LEE, T. W3C – Web Accessibility Initiative. Disponível em:
<http://www.w3.org/WAI/>. Acesso em 14 jul. 2018. 

BitTorrent.org - Disponível em: <http://www.bittorrent.org/beps/bep_0015.html>. 
Acesso em 15 jul. 2018.

ECMA-404 The JSON Data Interchange Standard – Introducing JSON. Disponível em:
<https://www.json.org/>. Acesso em 14 jul. 2018. 

De Faria, M Martins  - LIDANDO COM TRÁFEGO EGOÍSTA EM UMA REDE
BITTORRENT - UNIVERSIDADE FEDERAL DO ESTADO DO RIO DE JANEIRO
CENTRO DE CIÊNCIAS EXATAS E TECNOLÓGICAS (2010) -  Disponível em: <http://www2.uniriotec.br/ppgi/banco-de-dissertacoes-ppgi-unirio/ano-2010/lidando-com-trafego-egoista-em-uma-rede/at_download/file>. Acesso em 15 jul. 2018.

© Node.js Foundation - API Reference Documentation  Disponível em:
<https://nodejs.org/api/>. Acesso em 14 jul. 2018. 

Pltnorwich - Suporte ao biblioteca bignum Disponível em:
<https://github.com/nodejs/node-gyp/issues/1136>. Acesso em 15 jul. 2018.

RFC 8085 UDP Usage Guidelines, Disponível em:
<https://tools.ietf.org/html/rfc8085>. Acesso em 15 jul. 2018.