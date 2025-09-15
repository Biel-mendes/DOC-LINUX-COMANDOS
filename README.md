# Comandos Básicos do Terminal Linux

## Objetivo

Este documento reúne os principais comandos utilizados no terminal Linux, facilitando o gerenciamento de arquivos, diretórios e programas.

---

## Navegação e Gerenciamento de Diretórios

```bash
pwd
# Mostra o caminho (path) completo do diretório atual.
```

```bash
ls
# Lista todo o conteúdo do diretório atual.
```

```bash
cd <nome-pasta>
# Entra em uma das pastas disponíveis.

cd ..
# Retorna para o diretório anterior.

cd '<nome da sua pasta>'
# Entra em pastas com espaços no nome.
```

> **Dica:** Pressione <kbd>Tab</kbd> durante a digitação para autocompletar nomes de arquivos/pastas.

---

## Ajuda dos Comandos

```bash
<comando> --help
# Exibe todos os argumentos e opções disponíveis do comando informado.

man <comando>
# Exibe o manual completo do comando.
```

---

## Manipulação de Arquivos e Diretórios

```bash
mkdir <nome-de-diretorio>
# Cria um novo diretório com o nome especificado.
```

```bash
touch <nome-do-arquivo.extensão>
# Cria um arquivo vazio com o nome e extensão definidos.
```

```bash
echo <conteudo> > <nome-do-arquivo.extensão>
# Insere conteúdo no arquivo (cria o arquivo se não existir; sobrescreve o conteúdo anterior).

echo <conteudo> >> <nome-do-arquivo.extensão>
# Adiciona conteúdo ao final do arquivo (não sobrescreve o conteúdo existente).
```

```bash
rm <nome-do-arquivo.extensão>
# Remove (exclui) o arquivo do diretório.
```

```bash
mv <nome-antigo.extensão> <novo-nome.extensão>
# Renomeia ou move o arquivo para outro diretório.
```

```bash
rmdir <nome-diretorio>
# Remove um diretório vazio.

rm -r <nome-diretorio>
# Remove um diretório, mesmo que contenha arquivos dentro.
```

---

## Copiar e Mover Arquivos

```bash
cp <arquivo.extensão> <diretorio-destino>
# Copia o arquivo para outro diretório.

cp *.extensão <diretorio-destino>
# Copia todos os arquivos de uma extensão específica para outro diretório.

cp *.* <diretorio-destino>
# Copia todos os arquivos do diretório para outro destino.
```

```bash
mv <arquivo.extensão> <diretorio-destino>
# Move o arquivo para outro diretório.

mv *.extensão <diretorio-destino>
# Move todos os arquivos de uma extensão específica para outro diretório.

mv *.* <diretorio-destino>
# Move todos os arquivos do diretório para outro destino.
```

---

## Consulta e Visualização de Conteúdo de Arquivos

```bash
cat <arquivo>
# Exibe todo o conteúdo do arquivo.
```

```bash
less <arquivo>
# Visualiza o conteúdo do arquivo página por página.
```

```bash
head <arquivo>
# Exibe as primeiras linhas do arquivo.

tail <arquivo>
# Exibe as últimas linhas do arquivo.
```

```bash
sort <arquivo>
# Ordena as linhas do arquivo.

uniq <arquivo>
# Remove linhas duplicadas do arquivo.
```

```bash
wc -l <arquivo>
# Conta o número de linhas do arquivo.
```

```bash
grep <termo> <arquivo>
# Procura por linhas que contenham o termo no arquivo.

grep -r <termo> <diretorio>
# Procura recursivamente pelo termo em todos arquivos do diretório.
```

```bash
cut -d':' -f1 <arquivo>
# Separa o conteúdo por delimitador (exemplo: ':') e mostra a primeira coluna.
```

---

## Editores de Texto

### VI (Vim)

```bash
vi <arquivo.extensão>
# Abre o editor VI para editar o arquivo.

# Dentro do VI:
# - Pressione 'i' para entrar no modo de inserção (editar).
# - Após editar, pressione 'Esc' para sair do modo de edição.
# - Digite ':w' para salvar o arquivo.
# - Digite ':q' para sair do editor.
```

### Nano

```bash
nano <arquivo.extensão>
# Abre o editor Nano para editar o arquivo.
```

---

## Compactação e Descompactação de Arquivos

### ZIP

```bash
zip -r <diretorio.zip> <diretorio>
# Compacta um diretório em um arquivo .zip.

unzip <diretorio.zip>
# Descompacta o arquivo .zip.
```

### TAR

```bash
tar -czf <diretorio.tar.gz> <diretorio>
# Compacta um diretório em um arquivo .tar.gz.

tar -xzf <diretorio.tar.gz>
# Descompacta o arquivo .tar.gz.
```

---

## Permissões e Execução

```bash
chmod +x <arquivo.extensão>
# Torna o arquivo executável.

./<arquivo.extensão>
# Executa o arquivo se for um script ou binário.

bash <arquivo.extensão>
# Executa um script bash.
```

```bash
chown <usuario>:<grupo> <arquivo>
# Altera o dono do arquivo/diretório.
```

```bash
chmod 755 <arquivo>
# Altera as permissões do arquivo/diretório.
```

---

## Variáveis de Ambiente

```bash
echo $PATH
# Mostra as pastas configuradas na variável de ambiente PATH.

export PATH=$PATH:<caminho-diretorio>
# Adiciona um novo caminho à variável PATH para permitir execução de scripts/programas.
```

---

## Instalação de Programas e Atualização

```bash
sudo apt update
# Atualiza a lista de pacotes.

sudo apt upgrade
# Atualiza todos os pacotes instalados.

sudo apt install <nome-do-programa>
# Instala um programa via apt.

sudo <comando>
# Executa um comando com privilégios de superusuário.
```

---

## Informações do Sistema

```bash
df -h
# Mostra o uso do espaço em disco de forma legível.
```

```bash
free -h
# Exibe o uso de memória RAM.
```

```bash
top
# Mostra os processos em execução em tempo real.
```

```bash
htop
# Versão aprimorada do top (pode exigir instalação: sudo apt install htop).
```

```bash
uname -a
# Mostra informações detalhadas sobre o sistema operacional.
```

---

## Download e Rede

```bash
wget <url>
# Baixa arquivos da internet via terminal.

curl <url>
# Faz requisições HTTP, podendo baixar arquivos ou testar APIs.
```

```bash
ping <url-ou-ip>
# Testa a conectividade de rede.
```

```bash
ifconfig
# Exibe informações de rede (pode precisar do pacote net-tools).
```

---

## Histórico e Atalhos

```bash
history
# Mostra o histórico de comandos digitados.

!<número>
# Executa novamente o comando de número específico do history.
```

> **Dica:** Use <kbd>Ctrl</kbd> + <kbd>r</kbd> para pesquisar comandos anteriores no histórico.

---

## Outras Utilidades

```bash
date
# Mostra a data e hora atuais.
```

```bash
cal
# Mostra um calendário.
```

---

## Observação

Estes comandos cobrem a maioria das tarefas comuns no terminal Linux. Consulte os manuais (`man <comando>`) ou a opção `--help` para saber mais detalhes e opções de cada comando.
