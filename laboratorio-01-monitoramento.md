# Laboratório 01 — Monitoramento do Ubuntu MATE

## Objetivo

Praticar a observação do próprio computador Linux: processos em execução, portas em escuta, conexões de rede e informações básicas da interface.

**Escopo:** execute os comandos somente no seu computador ou em máquinas nas quais você tenha autorização. Este laboratório é apenas de observação; não tenta acessar outros dispositivos nem alterar configurações.

## Ambiente

- Sistema: Ubuntu MATE
- Ferramentas: comandos que já fazem parte do sistema (ps, top, ss, ip e hostname).

## Etapa 1 — Identificar o computador e o sistema

~~~bash
hostname
hostnamectl
~~~

Observe o nome do computador, a distribuição e a versão do kernel.

## Etapa 2 — Observar processos

~~~bash
ps aux
~~~

Para visualizar os processos que mais utilizam CPU:

~~~bash
ps aux --sort=-%cpu | head
~~~

Para abrir o monitor interativo:

~~~bash
top
~~~

Saia do top pressionando q. Não finalize processos desconhecidos.

## Etapa 3 — Verificar portas em escuta

~~~bash
ss -tuln
~~~

Significado das opções:
- -t: sockets TCP.
- -u: sockets UDP.
- -l: serviços aguardando conexões (escuta).
- -n: mostra endereços e portas em formato numérico.

Para ver também os processos associados, quando permitido:

~~~bash
sudo ss -tulnp
~~~

O uso de sudo aqui serve apenas para ampliar as informações exibidas. Leia a saída; não altere serviços.

## Etapa 4 — Consultar conexões

~~~bash
ss -tun
~~~

Esse comando mostra sockets TCP e UDP e ajuda a observar conexões e endpoints conhecidos pelo sistema naquele momento. A saída muda conforme os programas utilizados.

## Etapa 5 — Ver informações de rede

~~~bash
ip -brief address
ip route
~~~

O primeiro comando resume as interfaces e os endereços configurados. O segundo mostra as rotas conhecidas pelo computador.

## Etapa 6 — Registrar observações

Anote no seu relatório:
1. Qual distribuição e versão do Linux aparecem?
2. Quais processos aparecem no início da lista?
3. O comando ss -tuln mostrou alguma porta em escuta?
4. Qual interface de rede está ativa?
5. O que você aprendeu ao comparar ss -tuln e ss -tun?

Não publique endereços IP públicos, nomes de dispositivos, nomes de usuário ou outras informações pessoais. Se compartilhar a saída, oculte esses dados.

## O que este laboratório ensina

- Inspecionar processos Linux.
- Diferenciar portas em escuta de conexões observadas.
- Consultar interfaces e rotas de rede.
- Criar uma rotina básica de observação defensiva.

## Próximo laboratório

Analisar logs do sistema com journalctl e aprender a reconhecer eventos importantes.
