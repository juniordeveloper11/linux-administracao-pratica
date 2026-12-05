# Bash — principais comandos

Referência inicial para praticar Bash no Ubuntu MATE e em outras distribuições Linux.

Bash é um interpretador de comandos (shell). Ele recebe os comandos digitados no terminal e permite combinar ferramentas para administrar o sistema.

## 1. Navegação entre diretórios

~~~bash
pwd             # mostra o diretório atual
ls              # lista arquivos e diretórios
ls -lah         # inclui arquivos ocultos e detalhes
cd /etc         # entra no diretório /etc
cd ..           # volta um nível
cd ~            # vai para a pasta pessoal
clear           # limpa a tela
~~~

## 2. Criar, copiar, mover e remover arquivos

~~~bash
mkdir laboratorio             # cria um diretório
touch notas.txt               # cria um arquivo vazio
cp notas.txt copia.txt        # copia um arquivo
mv copia.txt backup.txt       # move ou renomeia
rm backup.txt                 # remove um arquivo
rmdir pasta-vazia             # remove um diretório vazio
~~~

Atenção: rm remove arquivos. Confira o caminho antes de executar. Evite opções recursivas ou comandos com sudo sem entender exatamente o efeito.

## 3. Consultar conteúdo de arquivos

~~~bash
cat notas.txt                 # mostra o conteúdo
less /etc/os-release          # permite navegar pelo conteúdo
head -n 10 notas.txt          # primeiras 10 linhas
tail -n 10 notas.txt          # últimas 10 linhas
tail -f arquivo.log           # acompanha novas linhas de um log
~~~

## 4. Pesquisar arquivos e textos

~~~bash
find ~ -name "notas.txt"      # procura pelo nome na pasta pessoal
grep "erro" arquivo.log       # procura a palavra erro
grep -in "erro" arquivo.log   # ignora maiúsculas e mostra linhas
~~~

## 5. Informações do sistema

~~~bash
whoami          # usuário atual
id              # UID, GID e grupos
hostname        # nome do computador
uname -a        # informações do kernel
hostnamectl     # informações do sistema
date            # data e hora
uptime          # tempo ligado e carga
free -h         # uso de memória
df -h           # espaço em disco
~~~

## 6. Processos e serviços

~~~bash
ps aux                  # lista processos
top                     # monitor interativo
pgrep nome              # procura processos pelo nome
systemctl status cron   # consulta o serviço cron
~~~

Antes de iniciar, parar ou reiniciar serviços, confirme sua finalidade.

## 7. Rede

~~~bash
ip -brief address   # resume interfaces e endereços IP
ip route            # mostra rotas
ss -tuln            # mostra portas TCP/UDP em escuta
ping -c 4 1.1.1.1   # testa conectividade com quatro pacotes
hostname -I         # mostra endereços IP do computador
~~~

## 8. Redirecionamento e combinação de comandos

~~~bash
echo "Meu primeiro teste Bash"       # imprime um texto
echo "anotação" > notas.txt          # grava e substitui o conteúdo
echo "outra linha" >> notas.txt      # acrescenta ao final
comando > saida.txt                  # grava a saída padrão
comando 2> erros.txt                 # grava mensagens de erro
comando1 | comando2                  # envia a saída ao próximo comando
~~~

Atenção: > substitui o conteúdo; >> acrescenta ao final.

## 9. Variáveis no Bash

~~~bash
nome="Junior"
sistema="Ubuntu MATE"
echo "$nome"
echo "$sistema"
~~~

Não coloque espaços em volta do sinal de igual ao atribuir uma variável.

## 10. Primeiro script Bash

Crie um arquivo chamado meu-primeiro-script.sh:

~~~bash
#!/usr/bin/env bash

nome="Estudante Linux"

echo "Olá, $nome!"
echo "Data e hora:"
date
echo "Diretório atual:"
pwd
~~~

Salve e execute:

~~~bash
chmod +x meu-primeiro-script.sh
./meu-primeiro-script.sh
~~~

## 11. Atalhos úteis do terminal

- Ctrl + C: interrompe o comando em execução.
- Ctrl + L: limpa a tela.
- Ctrl + A: vai para o início da linha.
- Ctrl + E: vai para o final da linha.
- Tab: completa comandos e caminhos.
- Seta para cima: recupera comandos anteriores.

## Exercícios para praticar

1. Mostre seu diretório atual e liste os arquivos.
2. Crie uma pasta chamada treino-bash.
3. Dentro dela, crie um arquivo anotacoes.txt.
4. Grave uma frase no arquivo usando echo.
5. Acrescente uma segunda frase usando >>.
6. Mostre o conteúdo com cat.
7. Consulte a memória com free -h.
8. Crie e execute o script Bash apresentado neste guia.

## Objetivo

Aprender a usar o terminal com segurança, entender comandos comuns e começar a automatizar tarefas simples de administração Linux com Bash.

Pratique em arquivos e diretórios de teste. Leia os comandos antes de executá-los e não rode scripts de origem desconhecida.
