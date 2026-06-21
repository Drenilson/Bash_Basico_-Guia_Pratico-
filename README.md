# Guia Prático de Bash Linux


> Material de estudo baseado nas videoaulas do professor **Blau Araújo**, do canal **[debxp](https://www.youtube.com/@debxp)**.
> Todo crédito pelo conteúdo original pertence ao professor. Este repositório é um **guia de revisão e referência prática pessoal**.
>
> *Qualquer semelhança não é mera coincidência.*

---

## Filosofia de Estudo

Este guia é construído sobre duas crenças fundamentais:

> **1. Quem ensina aprende duas vezes.**
> Documentar o que aprendemos é uma forma ativa de ensino. Ao escrever, organizamos o pensamento e consolidamos o conhecimento.

> **2. Quem aprende de verdade são os fazedores.**
> Cada capítulo termina com um laboratório prático. **Não pule os exercícios.** Ler sem praticar é o caminho mais curto para esquecer.

---

## Pré-requisitos

Antes de começar, certifique-se de ter:

- [ ] Um sistema baseado em **Linux** (preferencialmente Debian/Ubuntu ou derivados)
- [ ] Acesso ao **terminal de comandos**
- [ ] Um editor de texto instalado (**nano** para iniciantes, **vim** para os aventureiros)
- [ ] Curiosidade e disposição para **errar, testar e corrigir**

---

## Como Usar Este Guia

1. **Leia cada seção com o terminal aberto ao lado.** Não apenas leia: execute.
2. **Não copie e cole os exemplos.** Digite-os. A memória muscular importa.
3. **Realize todos os laboratórios** antes de avançar para o próximo capítulo.
4. **Anote suas dúvidas** e pesquise após concluir o exercício.

---

## Sumário

- [Capítulo 1 — O Ambiente: Entendendo o Terreno](#capítulo-1--o-ambiente-entendendo-o-terreno)
- [Capítulo 2 — Seu Primeiro Script](#capítulo-2--seu-primeiro-script)
- [Capítulo 3 — Variáveis: A Memória do Script](#capítulo-3--variáveis-a-memória-do-script)
- [Capítulo 4 — Expansões: O Pré-processamento do Bash](#capítulo-4--expansões-o-pré-processamento-do-bash)
- [Capítulo 5 — Controle de Fluxo: O Cérebro do Script](#capítulo-5--controle-de-fluxo-o-cérebro-do-script)
- [Capítulo 6 — Funções: Modularizando o Código](#capítulo-6--funções-modularizando-o-código)
- [Capítulo 7 — Configurando o Ambiente de Trabalho](#capítulo-7--configurando-o-ambiente-de-trabalho)
- [Capítulo 8 — Boas Práticas e Segurança](#capítulo-8--boas-práticas-e-segurança)
- [Referências](#-referências)
  

---

## Capítulo 1 — O Ambiente: Entendendo o Terreno

### 1.1 O que é o Shell e o Bash?

Imagine o **Kernel** do Linux como o motor de um navio, trancado em uma sala de máquinas onde ninguém pode entrar diretamente. O **Shell** é o oficial de comunicações no balcão de atendimento: ele recebe suas ordens, traduz para uma linguagem que o motor entenda e traz a resposta de volta.

| Conceito | O que é | Exemplo |
|----------|---------|---------|
| **Kernel** | Núcleo do SO. Gerencia hardware, memória e processos | Linux Kernel |
| **Shell** | Interface (tradutor) entre o usuário e o Kernel | `bash`, `zsh`, `sh` |
| **Bash** | O "dialeto" Shell mais popular no Linux | `/bin/bash` |

>  **Nota pessoal:** O meu Raspberry Pi 4 usa `zsh` por padrão. Para estudar com `bash`, basta digitar `bash` no terminal e pressionar Enter — a sessão passa a usar o Bash temporariamente.

---

### 1.2 Interface Interativa vs. Não-Interativa

| Modo | Como funciona | Analogia |
|------|--------------|----------|
| **Interativo** | Você digita um comando, o Shell responde imediatamente | Chat em tempo real |
| **Não-Interativo (Script)** | O Shell lê um arquivo com instruções e executa tudo em sequência | Uma carta com lista de tarefas |

---

### 1.3 Anatomia do Prompt de Comando

```
usuario@maquina:~/diretorio$
```

| Elemento | Significado |
|----------|-------------|
| `usuario` | Quem está operando |
| `maquina` | Nome do computador (hostname) |
| `~/diretorio` | Diretório atual (`~` = pasta home do usuário) |
| `$` | Usuário comum — poderes limitados |
| `#` | **Superusuário (root)** — poder total. Máximo cuidado! |

> **Atenção:** O símbolo `#` no prompt indica que você é root. Com grande poder vem grande responsabilidade — e nenhum sistema de proteção contra seus próprios erros.

---

### 1.4 Processos e PID

Cada terminal aberto ou script executado cria uma **sessão isolada**. O Linux identifica cada sessão com um número único chamado **PID (Process ID)**.

A variável especial `$$` armazena o PID da sessão atual:

```bash
# Verificando o PID da sua sessão
echo $$
```

```
# Saída de exemplo:
23499
```

> Abra outro terminal e execute `echo $$` novamente. O número será diferente — prova de que são instâncias completamente independentes.

---

### 1.5 Comandos Internos (Built-ins) vs. Utilitários Externos

Nem tudo que você digita pertence ao Bash. Alguns comandos são embutidos no Shell; outros são programas instalados no sistema.

| Tipo | O que é | Exemplos |
|------|---------|----------|
| **Built-in** | Embutido no Bash. Executa instantaneamente | `cd`, `echo`, `type`, `export` |
| **Utilitário externo** | Programa independente, localizado em pastas do sistema | `ls`, `mkdir`, `grep`, `apt` |

**Como descobrir a origem de qualquer comando:**

```bash
type cd
```
```
# Saída de exemplo:
cd is a shell builtin
```

```bash
type ls
```
```
# Saída de exemplo:
ls is /usr/bin/ls
```

---

### Laboratório 1

**Objetivo:** Explorar o ambiente Shell com seus próprios olhos.

```bash
# 1. Descubra qual Shell está ativo na sua sessão
echo $SHELL

# 2. Veja o PID da sessão atual
echo $$

# 3. Abra outro terminal e repita. Os PIDs são iguais?

# 4. Verifique a origem destes comandos
type pwd
type mkdir
type history
type echo

# 5. Identifique o usuário logado e o hostname
whoami
hostname

# 6. Navegue pelos diretórios e observe o prompt mudando
cd /
cd ~
cd /tmp
pwd
```

**Perguntas para reflexão:**
- Por que o PID muda entre sessões diferentes?
- O que acontece com o símbolo do prompt quando você usa `sudo su`?
- `echo` é um built-in ou utilitário externo? Verifique com `type`!

---

## Capítulo 2 — Seu Primeiro Script

### 2.1 O Shebang: A Identidade do Script

Todo script Bash começa com uma linha especial chamada **Shebang** (`#!`). Ela não é um comentário comum — é um sinalizador para o sistema operacional identificar qual programa deve interpretar o arquivo.

```bash
#!/usr/bin/env bash
```

> **Por que `/usr/bin/env bash` e não `/bin/bash` diretamente?**
> O `env` localiza onde o Bash está instalado no sistema atual. Isso torna o script **portável** — funciona mesmo que o Bash esteja em um caminho diferente em outra máquina.

---

### 2.2 Permissões: O Comando `chmod`

O Linux não executa qualquer arquivo de texto. Você precisa conceder **permissão de execução** explicitamente.

**Analogia:** O arquivo é um carro. Você pode abri-lo (leitura) e modificá-lo (escrita), mas sem a chave de ignição (permissão de execução), ele não sai do lugar.

```bash
# Verificar permissões atuais
ls -l meu_script.sh
# -rw-r--r-- → sem execução (não há 'x' na lista)

# Adicionar execução para TODOS
chmod +x meu_script.sh
# -rwxr-xr-x → agora é executável

# Adicionar execução SOMENTE para o dono do arquivo
chmod u+x meu_script.sh

# Remover execução
chmod -x meu_script.sh
```

| Símbolo | Representa |
|---------|------------|
| `u` | Dono do arquivo (user) |
| `g` | Grupo (group) |
| `o` | Outros (others) |
| `+x` | Adiciona permissão de execução |
| `-x` | Remove permissão de execução |

---

### 2.3 Criando e Executando seu Primeiro Script

Vamos construir o clássico "Olá, Mundo!" passo a passo, sem pular etapas:

```bash
# Passo 1: Crie o arquivo
> meu_script.sh

# Passo 2: Abra o editor
nano meu_script.sh
```

Dentro do editor, escreva **manualmente** (não copie e cole):

```bash
#!/usr/bin/env bash

echo "Olá, Mundo!"
echo "Usuário: $(whoami)"
echo "Data de hoje: $(date +%d/%m/%Y)"
```

```bash
# Passo 3: Salve e saia (no nano: Ctrl+X → Y → Enter)

# Passo 4: Tente executar SEM permissão (vai falhar — faça isso de propósito!)
./meu_script.sh

# Passo 5: Conceda a permissão de execução
chmod u+x meu_script.sh

# Passo 6: Execute com sucesso
./meu_script.sh
```

```
# Saída de exemplo:
Olá, Mundo!
Usuário: pi
Data de hoje: 18/06/2026
```

---

### 2.4 Formas de Executar um Script

| Método | Comando | Quando usar |
|--------|---------|-------------|
| **Caminho relativo** | `./script.sh` | Arquivo no diretório atual |
| **Caminho absoluto** | `/home/pi/scripts/script.sh` | De qualquer lugar |
| **Invocando o Bash** | `bash script.sh` | Sem precisar de `chmod +x` |
| **Source** | `source script.sh` ou `. script.sh` | Quando quer que o script afete a sessão atual |

> **Diferença importante entre `bash` e `source`:**
> - `bash script.sh` → cria um **subprocesso** (filho). Variáveis e mudanças de diretório ficam isoladas.
> - `source script.sh` → executa no **processo atual** (pai). Variáveis e `cd` afetam sua sessão.

---

### Laboratório 2

**Objetivo:** Criar, modificar e executar scripts do zero.

```bash
# Exercício 1: Crie um script chamado 'saudacao.sh' que:
# - Exiba uma saudação com seu nome
# - Mostre o diretório atual (use pwd ou $PWD)
# - Mostre quantos arquivos existem no diretório atual
# Dica:  `ls | wc -l`  conta linhas (= arquivos)

# Exercício 2: Teste os métodos de execução
# a) Execute com: ./saudacao.sh
# b) Execute com: bash saudacao.sh (sem chmod +x)
# c) Defina uma variável antes de rodar com source:
#    export minha_var="teste"
#    source ./saudacao.sh  ou  . ./saudacao.sh
#    Adicione 'echo $minha_var' dentro do script e veja o resultado

# Exercício 3: Quebre de propósito!
# Remova o shebang do script e execute. O que acontece?
# Adicione um erro de sintaxe intencional (ex: 'echoo'). Qual a mensagem de erro?
```

**Perguntas para reflexão:**
- O que acontece ao executar um script sem o Shebang?
- Qual a diferença entre `chmod +x` e `chmod u+x`?

---

## Capítulo 3 — Variáveis: A Memória do Script

Uma variável é como uma **etiqueta colada em uma gaveta**. Você coloca um valor lá dentro, escreve um nome na etiqueta e, toda vez que precisar daquela informação, chama pelo nome.

### 3.1 Regras de Ouro para Nomenclatura

O Bash é exigente. Um erro aqui causa bugs silenciosos difíceis de rastrear.

| Regra |  Correto  |  Errado  |
|-------|-----------|----------|
| Sem espaços ao redor do `=` | `nome="João"` | `nome = "João"` |
| Apenas letras, números e `_` | `meu_script_1` | `meu-script-1` |
| Não começar com número | `versao1` | `1versao` |
| Case Sensitive | `Fruta` ≠ `fruta` ≠ `FRUTA` | — |

---

### 3.2 Atribuição e Leitura

Para guardar um valor: use o nome puro. Para ler (expandir) o valor: use o cifrão (`$`).

```bash
#!/usr/bin/env bash

# Atribuição (sem espaços!)
curso="Bash Linux"
versao=5

# Leitura com $
echo "Aprendendo $curso versão $versao"

# Usando chaves para evitar ambiguidade
arquivo="log"
echo "Arquivo: ${arquivo}_backup.txt"   # log_backup.txt
echo "Arquivo: $arquivo_backup.txt"     # Vazio! Bash lê $arquivo_backup
```

```
# Saída de exemplo:
Aprendendo Bash Linux versão 5
Arquivo: log_backup.txt
Arquivo: .txt
```

> **Bom hábito:** Use `${variavel}` (com chaves) sempre que a variável estiver próxima a outros caracteres. Evita bugs silenciosos.

---

### 3.3 Tipos com o `declare`

O Bash trata tudo como texto por padrão. O `declare` adiciona comportamento específico a uma variável.

```bash
# -i: Inteiro (permite cálculos diretos)
declare -i contador=10
contador=contador+5
echo $contador      # 15

# -r: Somente leitura (readonly)
declare -r PI=3.14159
PI=3                # Erro: PI: readonly variable

# -l: Força minúsculas
declare -l texto="LINUX"
echo $texto         # linux

# -u: Força maiúsculas
declare -u grito="hello"
echo $grito         # HELLO
```

---

### 3.4 Arrays: Listas de Informações

Quando uma gaveta só não basta, você precisa de um **armário inteiro**. O Bash tem dois tipos de arrays.

#### Arrays Indexados (Numéricos) — índices começam em 0

```bash
frutas=("banana" "laranja" "abacate" "manga")

echo ${frutas[0]}       # banana (primeiro)
echo ${frutas[2]}       # abacate (terceiro)
echo ${frutas[-1]}      # manga (último)
echo ${frutas[@]}       # todos os elementos
echo ${#frutas[@]}      # 4 (total de elementos)

# Adicionar elemento
frutas+=("uva")

# Remover elemento por índice
unset frutas[1]

# Iterar sobre o array
for fruta in "${frutas[@]}"; do
    echo "- $fruta"
done
```

#### Arrays Associativos (Chave → Valor) — exige `declare -A`

```bash
# OBRIGATÓRIO: declarar com -A antes de usar
declare -A capitais

capitais[Brasil]="Brasília"
capitais[Argentina]="Buenos Aires"
capitais[Portugal]="Lisboa"

echo ${capitais[Brasil]}      # Brasília
echo ${!capitais[@]}          # Todas as chaves: Brasil Argentina Portugal
echo ${capitais[@]}           # Todos os valores
```

---

### 3.5 Variáveis Especiais do Bash

O Bash gerencia automaticamente um conjunto de variáveis que nos dão informações sobre o ambiente e o script:

| Variável | Significado | Exemplo |
|----------|-------------|---------|
| `$0` | Nome do script sendo executado | `./meu_script.sh` |
| `$1` ... `$9` | Argumentos passados ao script | `./script.sh foto.jpg` → `$1="foto.jpg"` |
| `$#` | Quantidade de argumentos | `./script.sh a b c` → `$#=3` |
| `$@` | Todos os argumentos (separados individualmente) | |
| `$?` | Status de saída do último comando | `0` = sucesso |
| `$$` | PID da sessão atual | `23499` |
| `$!` | PID do último processo em background | |

```bash
#!/usr/bin/env bash
# Execute como: ./info.sh argumento1 argumento2

echo "Nome do script: $0"
echo "Primeiro argumento: $1"
echo "Total de argumentos: $#"
echo "Todos os argumentos: $@"
echo "PID desta sessão: $$"

# Demonstrando $?
ls /diretorio_que_nao_existe
echo "Status (erro esperado): $?"    # Diferente de 0

ls /tmp
echo "Status (sucesso esperado): $?" # 0
```

---

### Laboratório 3

```bash
# Exercício 1: Script com argumentos
# Crie um script que receba um nome como argumento ($1)
# e exiba: "Olá, [nome]! Você está em [diretório atual]."
# Se nenhum argumento for passado, exiba uma mensagem de uso.

# Exercício 2: Arrays na prática
# Crie um array com 5 ferramentas de segurança:
# nmap, wireshark, burpsuite, metasploit, ghidra
# Exiba: o total, o primeiro, o último, e percorra todos com for

# Exercício 3: Explorando $?
# a) Execute um comando com sucesso e capture $?
# b) Execute um comando com erro e capture $?
# c) O que acontece com $? depois de um echo?
#    Teste: ls /nao_existe; echo "erro"; echo $?
#    Por que o valor muda?

# Exercício 4: declare
# Declare uma variável -r com o nome da sua distro Linux
# Tente modificá-la. O que acontece?
# Tente usar unset nela. Funciona?
```

---

## Capítulo 4 — Expansões: O Pré-processamento do Bash

As expansões são o "mise en place" do Bash: antes de entregar o prato ao chef (o comando), o Shell prepara os ingredientes. Entender expansões é a diferença entre um script frágil e um robusto.

### 4.1 Expansão de Chaves `{ }`: Gerador de Padrões

Gera múltiplas strings a partir de um padrão. Economiza digitação em massa.

```bash
# Sequências numéricas
echo {1..5}           # 1 2 3 4 5
echo {01..05}         # 01 02 03 04 05

# Sequências de letras
echo {a..f}           # a b c d e f

# Listas explícitas
echo foto.{jpg,png,gif}   # foto.jpg foto.png foto.gif

# Criando estrutura de um projeto inteiro de uma vez
mkdir -p projeto/{src,docs,tests,scripts}
ls projeto/           # docs  scripts  src  tests

# Criando pastas de aulas
mkdir aula_{01..10}
```

---

### 4.2 Expansão de Parâmetros: Manipulação de Strings

Uma das expansões mais poderosas do Bash. Permite manipular strings **sem** ferramentas externas como `sed` ou `awk`.

```bash
frase="Aprendendo Bash Linux"

# Comprimento da string
echo ${#frase}             # 21

# Substrings: ${variavel:início:tamanho}
echo ${frase:0:10}         # Aprendendo
echo ${frase:11}           # Bash Linux

# Alteração de caixa
echo ${frase^^}            # APRENDENDO BASH LINUX
echo ${frase,,}            # aprendendo bash linux

# Substituição: ${variavel/padrão/substituto}
echo ${frase/Bash/Shell}   # Aprendendo Shell Linux
echo ${frase//a/A}         # AprendAndo BAsh Linux (todas as ocorrências)
```

#### Remoção de padrões — muito útil para caminhos e extensões

```bash
arquivo="relatorio_final.pdf"

# Remove do FIM (%) — menor ocorrência
echo ${arquivo%.pdf}       # relatorio_final

# Remove do INÍCIO (#) — menor ocorrência
echo ${arquivo#*_}         # final.pdf

caminho="/home/pi/scripts/meu_script.sh"

# Remove tudo até a última / (## = maior ocorrência do início)
echo ${caminho##*/}        # meu_script.sh

# Remove da última / em diante (% = menor ocorrência do fim)
echo ${caminho%/*}         # /home/pi/scripts
```

#### Lógica de existência — proteção contra variáveis vazias

```bash
# Usa "Visitante" se $nome estiver vazio (NÃO salva)
echo ${nome:-"Visitante"}

# Define E SALVA "Visitante" se $nome estiver vazio
echo ${nome:="Visitante"}
echo $nome    # Visitante

# Encerra com mensagem de erro se vazio
echo ${nome:?"Erro: variável nome não definida!"}
```

---

### 4.3 Substituição de Comandos `$( )`

Executa um comando e usa a saída como se fosse texto digitado.

```bash
# Forma moderna (use sempre esta)
data_atual=$(date +%d/%m/%Y)
usuario=$(whoami)
total_arquivos=$(ls /tmp | wc -l)

echo "Usuário $usuario gerou este relatório em $data_atual"
echo "Existem $total_arquivos arquivos em /tmp"

# Forma antiga com backtick (funciona, mas evite — dificulta leitura)
data_antiga=`date +%d/%m/%Y`
```

---

### 4.4 Expansão Aritmética `$(( ))`

Realiza cálculos matemáticos inteiros diretamente no Bash.

```bash
a=10
b=3

echo $((a + b))     # 13
echo $((a - b))     # 7
echo $((a * b))     # 30
echo $((a / b))     # 3  ← divisão inteira! Trunca o decimal
echo $((a % b))     # 1  ← resto da divisão
echo $((a ** b))    # 1000 ← potência

# Incremento e decremento
contador=0
((contador++))
echo $contador      # 1
((contador += 5))
echo $contador      # 6
```

> **Limitação:** O Bash só faz aritmética com **inteiros**. Para números decimais, use `bc`:
> ```bash
> echo "scale=2; 10/3" | bc    # 3.33
> ```

---

### 4.5 Curingas (Globbing): Filtro de Arquivos

O Bash usa símbolos especiais para casar padrões de nomes de arquivos no disco.

| Símbolo | Função | Exemplo |
|---------|--------|---------|
| `*` | Zero ou mais caracteres quaisquer | `*.log` → todos os logs |
| `?` | Exatamente 1 caractere qualquer | `foto?.jpg` → foto1.jpg, fotoA.jpg |
| `[abc]` | Um dos caracteres listados | `[rR]elatorio.txt` |
| `[a-z]` | Intervalo de caracteres | `arquivo[0-9].sh` |
| `[^abc]` | Qualquer caractere EXCETO os listados | `[^0-9]*.txt` |

```bash
# Listar apenas scripts Shell
ls *.sh

# Mover todos os logs de um período
mv log_202[45]_*.txt /backup/

# Tornar todos os .sh do diretório executáveis
chmod +x *.sh
```

---

### Laboratório 4

```bash
# Exercício 1: Expansão de chaves
# Crie em UMA única linha a seguinte estrutura:
# pentest/
# ├── reconhecimento/
# ├── exploracao/
# ├── pos-exploracao/
# └── relatorios/

# Exercício 2: Manipulação de strings
# Dado: caminho="/home/pi/projetos/malware_analysis/sample_01.exe"
# Extraia usando SOMENTE expansão de parâmetros (sem cut, sed ou awk):
# a) Apenas o nome do arquivo (sample_01.exe)
# b) Apenas a extensão (exe)
# c) O diretório sem o arquivo (/home/pi/projetos/malware_analysis)
# d) O nome sem extensão (sample_01)

# Exercício 3: Aritmética
# Crie um script que calcule quantos segundos existem em:
# a) 1 minuto  b) 1 hora  c) 1 dia  d) 1 semana
# Exiba os resultados com mensagens claras

# Exercício 4: Combinando expansões
# Crie um script que:
# - Capture o usuário atual com $()
# - Conte os arquivos .sh no diretório atual com $()
# - Exiba: "[usuário] possui [N] scripts no diretório [diretório]"
```

---

## Capítulo 5 — Controle de Fluxo: O Cérebro do Script

Até aqui nossos scripts executavam comandos de cima para baixo, um a um. O controle de fluxo é o que transforma um script em algo que **pensa e reage**.

### 5.1 O Status de Saída: A Moeda de Troca do Bash

Todo comando executado devolve um número ao encerrar. Esta é a base de toda tomada de decisão no Shell.

```
0       → Sucesso. O comando fez o que deveria.
1-255   → Algum tipo de falha.
```

```bash
# Sucesso
ls /tmp
echo "Status: $?"     # 0

# Falha
ls /diretorio_falso
echo "Status: $?"     # 2

# Definindo o status de saída do seu próprio script
exit 0    # Indica que o script terminou com sucesso
exit 1    # Indica erro genérico
```

---

### 5.2 O Comando `test` e Operadores de Comparação

O `test` avalia condições e retorna `0` (verdadeiro) ou `1` (falso). A sintaxe `[ ]` é equivalente e mais usada.

#### Operadores para Strings

| Operador | Significado |
|----------|-------------|
| `=` | Igual |
| `!=` | Diferente |
| `-z` | String vazia (zero length) |
| `-n` | String não vazia |

#### Operadores para Números

| Operador | Significado |
|----------|-------------|
| `-eq` | Igual (equal) |
| `-ne` | Diferente (not equal) |
| `-lt` | Menor que (less than) |
| `-le` | Menor ou igual (less or equal) |
| `-gt` | Maior que (greater than) |
| `-ge` | Maior ou igual (greater or equal) |

#### Operadores para Arquivos

| Operador | Verificação |
|----------|-------------|
| `-e arquivo` | Existe (qualquer tipo) |
| `-f arquivo` | É um arquivo regular |
| `-d arquivo` | É um diretório |
| `-r arquivo` | Tem permissão de leitura |
| `-w arquivo` | Tem permissão de escrita |
| `-x arquivo` | Tem permissão de execução |
| `-s arquivo` | Não está vazio (size > 0) |

#### `[ ]` vs `[[ ]]`

| Característica | `[ ]` | `[[ ]]` |
|----------------|-------|---------|
| Padrão POSIX | Sim | Não (específico do Bash) |
| Regex com `=~` | Não | Sim |
| AND / OR | `-a` / `-o` | `&&` / `\|\|` |
| Variáveis sem aspas | Perigoso | Seguro |

> **Recomendação:** Use `[[ ]]` nos seus scripts Bash. É mais seguro e mais poderoso.

---

### 5.3 Estrutura `if / elif / else`

```bash
#!/usr/bin/env bash

nota=$1

if [[ $nota -ge 7 ]]; then
    echo "Aprovado!"
elif [[ $nota -ge 5 ]]; then
    echo "Recuperação."
else
    echo "Reprovado."
fi
```

**Exemplo real — validando argumentos:**

```bash
#!/usr/bin/env bash

arquivo=$1

# Verifica se argumento foi passado
if [[ -z "$arquivo" ]]; then
    echo "Uso: $0 <arquivo>"
    exit 1
fi

# Verifica se o arquivo existe
if [[ -f "$arquivo" ]]; then
    echo "Arquivo: $arquivo"
    echo "Tamanho: $(du -h "$arquivo" | cut -f1)"
    echo "Linhas: $(wc -l < "$arquivo")"
else
    echo "Erro: '$arquivo' não é um arquivo válido."
    exit 2
fi
```

#### Os Operadores `&&` e `||` no Shell

```bash
# Executa o segundo SOMENTE se o primeiro tiver SUCESSO (&&)
mkdir nova_pasta && cd nova_pasta

# Executa o segundo SOMENTE se o primeiro FALHAR (||)
cd /nao_existe || echo "Diretório não encontrado."

# Padrão comum: "valide ou aborte com mensagem"
[[ -d "$1" ]] || { echo "Erro: não é um diretório."; exit 1; }
```

---

### 5.4 Estrutura `case`

O `case` é como um `if/elif` múltiplo, mas muito mais limpo quando há muitas opções possíveis.

```bash
#!/usr/bin/env bash

extensao="${1##*.}"

case "$extensao" in
    sh|bash)
        echo "Script Shell"
        ;;
    py)
        echo "Script Python"
        ;;
    c|cpp)
        echo "Código C/C++"
        ;;
    pdf|docx|txt)
        echo "Documento"
        ;;
    jpg|jpeg|png|gif)
        echo "Imagem"
        ;;
    exe|dll)
        echo "Executável Windows — possível amostra de malware!"
        ;;
    *)
        echo "Tipo desconhecido: .$extensao"
        ;;
esac
```

---

### 5.5 Laços de Repetição

#### `for` — Iterando sobre listas

```bash
# Lista explícita
for ferramenta in nmap wireshark burpsuite metasploit; do
    echo "- $ferramenta"
done

# Range numérico
for i in {1..5}; do
    echo "Iteração $i"
done

# Iterando sobre arquivos
for arquivo in *.sh; do
    echo "Script: $arquivo"
    chmod +x "$arquivo"
done

# Forma estilo C — útil quando precisa do índice
for ((i=0; i<10; i++)); do
    echo "Posição: $i"
done
```

#### `while` — Enquanto a condição for verdadeira

```bash
# Loop com contador
contador=1
while [[ $contador -le 5 ]]; do
    echo "Rodada $contador"
    ((contador++))
done

# Lendo um arquivo linha por linha
while IFS= read -r linha; do
    echo "Linha: $linha"
done < arquivo.txt

# Aguardando uma condição do sistema
while ! ping -c1 google.com &>/dev/null; do
    echo "Sem conexão. Aguardando..."
    sleep 5
done
echo "Conexão estabelecida!"
```

#### `until` — Até a condição ser verdadeira (inverso do while)

```bash
tentativas=0
until [[ -f "arquivo_esperado.txt" ]]; do
    echo "Aguardando... tentativa $((++tentativas))"
    sleep 2
done
echo "Arquivo encontrado após $tentativas tentativas!"
```

#### `select` — Menu interativo no terminal

```bash
#!/usr/bin/env bash

echo "Escolha uma ferramenta:"
select ferramenta in "nmap" "netcat" "curl" "Sair"; do
    case $ferramenta in
        nmap)    echo "Iniciando varredura com nmap..."; break ;;
        netcat)  echo "Abrindo netcat..."; break ;;
        curl)    echo "Fazendo requisição com curl..."; break ;;
        Sair)    echo "Encerrando."; break ;;
        *)       echo "Opção inválida. Tente novamente." ;;
    esac
done
```

#### Controles de Laço: `break` e `continue`

```bash
for i in {1..10}; do
    [[ $i -eq 3 ]] && continue   # Pula a iteração 3
    [[ $i -eq 7 ]] && break      # Encerra no 7
    echo "Número: $i"
done
# Saída: 1 2 4 5 6
```

---

### Laboratório 5

```bash
# Exercício 1: Verificador de arquivo
# Crie um script que receba um caminho como argumento e informe:
# - Se existe
# - Se é arquivo regular ou diretório
# - Se tem permissão de leitura, escrita e execução (cada uma separada)
# - Seu tamanho com du -h

# Exercício 2: Calculadora com case
# Crie um script: ./calc.sh 10 + 5
# Use case para tratar os operadores: + - * /
# Valide se foram passados exatamente 3 argumentos

# Exercício 3: Relatório de scripts
# Use um for para iterar sobre todos os arquivos .sh do diretório atual
# Para cada arquivo, exiba: nome, tamanho, data de modificação (use ls -l)
# e se tem permissão de execução

# Exercício 4: Validador de entrada com while
# Crie um script que:
# - Peça ao usuário um número entre 1 e 10 (use 'read')
# - Só avance quando o número for válido
# - Exiba uma mensagem diferente para cada número (1-3: baixo, 4-7: médio, 8-10: alto)
```

---

## Capítulo 6 — Funções: Modularizando o Código

Funções são blocos de código reutilizáveis. Em vez de copiar e colar a mesma lógica repetidamente, você a define uma vez e chama quantas vezes precisar. São a base para escrever scripts **legíveis e mantidos**.

### 6.1 Criando e Chamando Funções

```bash
#!/usr/bin/env bash

# Sintaxe 1 — recomendada (mais compatível)
minha_funcao() {
    echo "Olá da função!"
}

# Sintaxe 2 — também funciona
function outra_funcao {
    echo "Também funciona."
}

# Chamando funções (sem parênteses!)
minha_funcao
outra_funcao
```

> **Importante:** A função deve ser **definida antes de ser chamada** no script.

---

### 6.2 Parâmetros em Funções

As funções recebem parâmetros da mesma forma que scripts: `$1`, `$2`, `$#`, etc.

```bash
#!/usr/bin/env bash

saudacao() {
    local nome="$1"
    local hora=$(date +%H)

    if [[ $hora -lt 12 ]]; then
        echo "Bom dia, $nome!"
    elif [[ $hora -lt 18 ]]; then
        echo "Boa tarde, $nome!"
    else
        echo "Boa noite, $nome!"
    fi
}

saudacao "Maria"
saudacao "João"
```

---

### 6.3 Valores de Retorno

O Bash não retorna valores como outras linguagens — ele retorna apenas **status de saída** (0-255). Para retornar dados reais, use `echo` combinado com substituição de comando.

```bash
#!/usr/bin/env bash

# Retornando STATUS (0 = sucesso, outro = erro)
arquivo_existe() {
    [[ -f "$1" ]]    # Retorna 0 se verdadeiro, 1 se falso
}

if arquivo_existe "/etc/passwd"; then
    echo "Arquivo existe!"
fi

# Retornando DADOS via echo
obter_extensao() {
    echo "${1##*.}"
}

ext=$(obter_extensao "relatorio.pdf")
echo "Extensão: $ext"    # pdf
```

---

### 6.4 Escopo de Variáveis: `local`

Esta é uma das **armadilhas mais comuns** no Bash. Por padrão, variáveis dentro de funções são **globais** e vazam para o script inteiro.

```bash
#!/usr/bin/env bash

# SEM local — variável vaza!
funcao_perigosa() {
    resultado="fui criado dentro da função"
}

# COM local — variável fica contida
funcao_segura() {
    local resultado="também fui criado dentro da função"
}

funcao_perigosa
echo "Após funcao_perigosa: '$resultado'"   # Exibe o valor vazado!

funcao_segura
echo "Após funcao_segura: '$resultado'"     # Ainda o valor anterior
```

> **Regra de ouro:** Use **sempre** `local` para variáveis dentro de funções, a menos que você intencionalmente queira modificar uma variável global.

---

### 6.5 Biblioteca de Funções Reutilizáveis

Uma técnica poderosa: concentrar funções comuns em um arquivo separado e importá-lo com `source`.

```bash
# Arquivo: lib_utils.sh
#!/usr/bin/env bash

log_info() {
    echo "[INFO]  $(date +%H:%M:%S) — $1"
}

log_erro() {
    echo "[ERRO]  $(date +%H:%M:%S) — $1" >&2
}

log_ok() {
    echo "[OK]    $(date +%H:%M:%S) — $1"
}

verificar_root() {
    if [[ $EUID -ne 0 ]]; then
        log_erro "Este script precisa ser executado como root."
        exit 1
    fi
}

verificar_dependencia() {
    local cmd="$1"
    if ! command -v "$cmd" &>/dev/null; then
        log_erro "Dependência não encontrada: $cmd"
        exit 1
    fi
    log_ok "Dependência encontrada: $cmd"
}
```

```bash
# Arquivo: meu_script.sh
#!/usr/bin/env bash

source ./lib_utils.sh    # Importa todas as funções da biblioteca

log_info "Script iniciado"
verificar_dependencia "curl"
verificar_dependencia "jq"
log_ok "Todas as dependências satisfeitas"
```

---

### Laboratório 6

```bash
# Exercício 1: Crie uma biblioteca pessoal (lib_bash.sh) com:
# - linha_divisoria(): imprime 50 traços (-)
# - titulo(texto): imprime o texto entre duas linhas divisórias
# - pausar(): exibe "Pressione Enter para continuar..." e aguarda input

# Exercício 2: Função com retorno real
# Crie uma função 'contar_linhas(arquivo)' que:
# - Retorna status 1 se o arquivo não existir
# - Retorna o número de linhas via echo
# Use: total=$(contar_linhas "arquivo.txt") && echo "Total: $total"

# Exercício 3: Demonstração de escopo
# Crie um script que mostre claramente a diferença entre
# uma variável declarada com e sem 'local' dentro de uma função.
# Documente o comportamento observado como comentários no próprio script.

# Exercício 4: Script modular
# Crie um script principal que importe lib_bash.sh e use
# todas as funções criadas no Exercício 1 para exibir
# um relatório formatado sobre o sistema (hostname, usuário, uptime, etc.)
```

---

## Capítulo 7 — Configurando o Ambiente de Trabalho

### 7.1 A Variável PATH

O **PATH** é a lista de diretórios onde o Shell procura por executáveis. É por isso que `ls` funciona de qualquer lugar, mas `./meu_script.sh` precisa do `./`.

```bash
# Ver o PATH atual
echo $PATH
```
```
# Saída de exemplo:
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

---

### 7.2 Adicionando seus Scripts ao PATH (Configuração Permanente)

```bash
# Passo 1: Criar o diretório para seus scripts pessoais
mkdir ~/bin

# Passo 2: Mover/copiar seus scripts para lá
cp meu_script.sh ~/bin/
chmod +x ~/bin/meu_script.sh

# Passo 3: Adicionar ao PATH no .bashrc
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc

# Passo 4: Recarregar o .bashrc na sessão atual (sem fechar o terminal)
source ~/.bashrc

# Passo 5: Verificar se funcionou
echo $PATH    # ~/bin (ou /home/usuario/bin) deve aparecer no início

# A partir de agora, pode chamar de qualquer lugar:
meu_script.sh
```

> **Aviso do professor Blau Araújo:** **Não adicione suas pastas de testes ao PATH.** Testes são para errar e aprender (não queremos scripts experimentais disponíveis para o sistema inteiro).

---

### 7.3 O Arquivo `.bashrc`

O `.bashrc` é executado automaticamente em cada nova sessão interativa do Bash. É o lugar certo para configurar aliases, funções e variáveis de ambiente pessoais.

```bash
# Abrir para edição
nano ~/.bashrc
```

**Exemplos de personalizações úteis:**

```bash
# ── Aliases ──────────────────────────────────────────────
alias ll='ls -lah'
alias la='ls -A'
alias l='ls -CF'
alias ..='cd ..'
alias ...='cd ../..'
alias grep='grep --color=auto'
alias df='df -h'
alias du='du -h'

# ── Variáveis de ambiente ─────────────────────────────────
export EDITOR='nano'
export HISTSIZE=10000
export HISTFILESIZE=10000
export HISTCONTROL=ignoredups:erasedups   # Sem duplicatas no histórico

# ── Funções rápidas ───────────────────────────────────────
# Cria e entra no diretório de uma vez
mkcd() { mkdir -p "$1" && cd "$1"; }

# Extrai qualquer arquivo comprimido
extrair() {
    case "$1" in
        *.tar.gz|*.tgz) tar xzf "$1" ;;
        *.tar.bz2)       tar xjf "$1" ;;
        *.zip)           unzip "$1" ;;
        *.gz)            gunzip "$1" ;;
        *.7z)            7z x "$1" ;;
        *)               echo "Formato não suportado: $1" ;;
    esac
}
```

```bash
# Após editar, sempre recarregue:
source ~/.bashrc
```

---

## Capítulo 8 — Boas Práticas e Segurança

### 8.1 Cabeçalho Padrão de Script

Todo script profissional deve ter um cabeçalho que explica o que ele faz, sem precisar ler o código:

```bash
#!/usr/bin/env bash
# =============================================================================
# Nome:          nome_do_script.sh
# Descrição:     O que este script faz, em uma linha objetiva
# Autor:         Seu Nome
# Data:          DD/MM/AAAA
# Versão:        1.0
# Uso:           ./nome_do_script.sh [opções] <argumento>
# Dependências:  curl, jq (instale com: apt install curl jq)
# =============================================================================
```

---

### 8.2 Opções de Segurança com `set`

Estas opções transformam seu script de "funciona às vezes" para "falha de forma previsível".

```bash
#!/usr/bin/env bash
set -euo pipefail
# Coloque esta linha logo após o shebang em todos os seus scripts.
```

| Opção | O que faz | Por que usar |
|-------|-----------|--------------|
| `set -e` | Para na primeira falha | Evita que erros silenciosos continuem |
| `set -u` | Trata variável não definida como erro | Detecta typos em nomes de variáveis |
| `set -o pipefail` | Propaga erros dentro de pipes | `cmd1 \| cmd2` falha se `cmd1` falhar |
| `set -x` | Exibe cada comando antes de executar | Útil para depuração (debug) |

---

### 8.3 Boas Práticas Essenciais

```bash
# SEMPRE use aspas em variáveis que podem conter espaços
arquivo="meu arquivo.txt"
rm "$arquivo"          # Correto — um argumento
rm $arquivo            # ERRADO — rm vê dois argumentos: "meu" e "arquivo.txt"

# Valide os argumentos antes de usar
if [[ $# -lt 1 ]]; then
    echo "Uso: $0 <arquivo>"
    exit 1
fi

# Mensagens de erro vão para stderr (>&2), não stdout
echo "Erro: arquivo não encontrado." >&2
exit 1

# Use local em funções
minhaFuncao() {
    local var="valor"
}

# Use command -v para verificar se um programa existe
if ! command -v curl &>/dev/null; then
    echo "curl não está instalado." >&2
    exit 1
fi

# EVITE: chmod 777
chmod 777 script.sh    # Qualquer um pode ler, escrever e executar
chmod u+x script.sh    # Prefira: só o dono executa

# EVITE: executar scripts desconhecidos como root sem inspecioná-los
sudo bash script_da_internet.sh   # Leia o código antes!
```

---

### 8.4 Depuração (Debug)

```bash
# Método 1: set -x — exibe cada linha antes de executar
set -x
seu_codigo_aqui
set +x    # Desativa o verbose

# Método 2: executar o script inteiro em modo debug
bash -x meu_script.sh

# Método 3: checar sintaxe sem executar
bash -n meu_script.sh

# Método 4: echo estratégico (remova após corrigir)
echo "[DEBUG] valor de variavel: '$variavel'" >&2

# Ferramenta externa: ShellCheck — analisa e aponta problemas
# Instalar: apt install shellcheck
shellcheck meu_script.sh
```

---

## Referências

| Recurso | Tipo | Link |
|---------|------|------|
| **Canal debxp** — Blau Araújo | YouTube | [youtube.com/@debxp](https://www.youtube.com/@debxp) |
| **Bash Manual** — GNU | Documentação oficial | [gnu.org/software/bash/manual](https://www.gnu.org/software/bash/manual/) |
| **Bash Cheatsheet** | Referência rápida | [devhints.io/bash](https://devhints.io/bash) |
| **ShellCheck** | Analisador estático de scripts | [shellcheck.net](https://www.shellcheck.net) |
| **Explainshell** | Explica qualquer comando | [explainshell.com](https://explainshell.com) |
| **Bash Pitfalls** | Armadilhas comuns | [mywiki.wooledge.org/BashPitfalls](https://mywiki.wooledge.org/BashPitfalls) |

---

🐧 
