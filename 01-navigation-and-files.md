# 01 - Navegação e manipulação do sistema de arquivos

O Linux é consideravelmente mais leve e modular que sistemas como o Windows (o Ubuntu Server, por exemplo, consegue rodar liso com apenas 512MB de RAM). Por ser open-source, ele é a base da infraestrutura da internet e da segurança da informação.

## Onde o Linux é Utilizado?
Na área de CyberSec e no mundo real, você vai trombar com o Linux controlando:
* **Infraestrutura Web:** A esmagadora maioria dos servidores e sites que você vai analisar ou atacar.
* **Sistemas Embarcados:** Painéis de carros, roteadores e dispositivos IoT.
* **PoS (Point of Sale):** Caixas registradoras e terminais de pagamento.
* **Sistemas Críticos:** Controladores de semáforos e sensores industriais.

### Sabores do Linux (Distros)
O nome "Linux" é um termo guarda-chuva para sistemas baseados em **UNIX**. Como o código é aberto, existem distribuições (distros) para todas as necessidades. **Ubuntu** e **Debian** são as mais comuns pela sua versatilidade, podendo rodar tanto como servidores de aplicações quanto como desktops completos.

---

## Primeiros Passos no Terminal (A Base de Tudo)

Ao conseguir acesso a uma máquina alvo em um Pentest ou CTF, você **não terá uma interface gráfica (GUI)**. Todo o seu trabalho será puramente baseado em texto através do **Terminal**.

### Comandos de Reconhecimento Inicial

| Comando | O que faz | Exemplo Prático | Aplicação em CyberSec |
| :--- | :--- | :--- | :--- |
| `whoami` | Mostra o usuário atual logado. | `whoami` | Saber o seu nível de privilégio no alvo (ex: se você é usuário comum ou `root`). |
| `echo` | Printa um texto na tela (como o `print` do Python). | `echo "Hello Friend!"` | Usado para exibir mensagens em scripts ou injetar textos. |

> 💡 **Nota de Sintaxe:** Ao usar o `echo`, se o seu texto tiver espaços, envolva-o sempre em aspas duplas: `echo "Texto com espaco"`. Se for uma palavra única, as aspas são opcionais.

---

## Interagindo com o Sistema de Arquivos

Para se mover pelo sistema alvo de forma eficiente sem depender de cliques, quatro comandos formam a sua base:

### 1. `pwd` (Print Working Directory)
Garante que você saiba exatamente onde está pisando no mapa do sistema operacional.

```bash
tryhackme@linux1:~/Documents$ pwd
/home/ubuntu/Documents

````
- Utilidade: Se você achar um diretório importante, use o pwd para pegar o caminho absoluto exato para conseguir voltar ali depois via cd.


```bash
2. ls (Listing)
Lista o conteúdo do diretório atual. Mostra quais pastas e arquivos estão disponíveis ali.
tryhackme@linux1:~$ ls
'Important Files'  'My Documents'   Notes   Pictures
Pro Tip: Você pode listar o conteúdo de outra pasta sem precisar ir até ela passando o caminho: ls Pictures ou ls /var/log/.

````
````Bash
3. cd (Change Directory)
Serve para você navegar e se movimentar entre as pastas do sistema.
cd Pictures

cd nome_pasta/      # entra na pasta
cd ..               # sobe um nível (volta pro pai)
cd ../..            # sobe dois níveis
cd ~                # vai direto pra sua pasta home (/home/kali)
cd /                # vai pra raiz do sistema
cd -                # volta pro último diretório que você estava (bem útil!)

``````
````Bash
4. cat (Concatenate)
Exibe na tela o conteúdo de um arquivo de texto, log ou script.
tryhackme@linux1:~/Documents$ cat todo.txt
Here's something important for me to do later!
Foco em CyberSec: Arquivos de texto em servidores são minas de ouro. É com o cat que você vai ler arquivos de configuração expostos, caçar senhas esquecidas em arquivos .txt, chaves SSH ou capturar as flags dos desafios.
Pro Tip: Você pode ler um arquivo de longe passando o caminho completo: cat /home/ubuntu/Documents/todo.txt.


``````
````Bash
5. `ls -la` (Listing com Flags Avançadas)
O comando `ls` puro é bom, mas em CyberSec você precisa ver além da superfície. A flag `-l` mostra os detalhes em formato de lista (permissões, dono, tamanho) e a flag `-a` mostra **todos** os arquivos, incluindo os ocultos.
```bash
tryhackme@linux1:~$ ls -la
drwxr-xr-x  2 tryhackme tryhackme 4096 Jun 27 23:15 .
drwxr-xr-x  5 tryhackme tryhackme 4096 Jun 27 23:15 ..
-rw-r--r--  1 tryhackme tryhackme  220 Jun 27 23:15 .bash_logout
-rw-r--r--  1 tryhackme tryhackme   50 Jun 27 23:15 .hidden_flag
-rw-rw-r--  1 tryhackme tryhackme    0 Jun 27 23:15 todo.txt

````
- Foco em CyberSec: No Linux, qualquer arquivo ou pasta que começa com um ponto (.) fica oculto (ex: .hidden_flag ou .bash_history). Atacantes costumam esconder ferramentas e scripts maliciosos usando essa técnica. Sempre use **ls -la para fazer o reconhecimento de uma pasta**.
````
``d`` no início = é uma pasta (diretório)
``-`` no início = é um arquivo comum
``O`` resto (rwxr-xr-x) = permissões (quem pode ler, escrever, executar)

````
## 5.5. Entendendo Permissões (`rwxr-xr-x`)

Depois de rodar `ls -la`, você vai se deparar com uma string tipo `drwxr-xr-x` na frente de cada arquivo/pasta. Saber ler essa string é fundamental em CyberSec — é assim que você identifica arquivos mal configurados, chaves privadas expostas, ou scripts com permissão perigosa demais.

### 5.5.1 Estrutura geral

A string sempre segue o mesmo padrão: **1 caractere de tipo + 3 blocos de 3 caracteres.**

```
d rwx r-x r-x
│ │   │   │
│ │   │   └── Outros (Others) — qualquer outro usuário do sistema
│ │   └────── Grupo (Group) — membros do grupo dono do arquivo
│ └────────── Dono (User/Owner) — o usuário dono do arquivo
└──────────── Tipo do arquivo (d = diretório, - = arquivo comum)
```

⚠️ **Ponto de atenção:** sempre conte de 3 em 3, começando depois do primeiro caractere (tipo). Não existe permissão "solta" — cada bloco tem sempre 3 posições, mesmo que alguma delas seja `-` (negada).

### 5.5.2 O que cada letra dentro do bloco significa

```
r w x
│ │ │
│ │ └── execute — executar (se for programa/script) ou entrar (se for pasta)
│ └──── write   — escrever/modificar/apagar
└────── read    — ler o conteúdo
```

- **`r`** = permissão concedida
- **`-`** = permissão negada naquele quesito específico

### 5.5.3 Exemplo prático — comparando duas linhas reais

```bash
kali@kali:~$ ls -la
drwxr-xr-x  2 kali kali 4096 Jul 30 18:01 .
drwx------ 20 kali kali 4096 Aug  1 17:55 ..
```

**Linha 1 — `drwxr-xr-x` (o diretório atual, representado por `.`)**

| Bloco | Quem | Permissões | Significado |
|---|---|---|---|
| `d` | — | — | É um diretório |
| `rwx` | Dono (kali) | Ler, escrever, executar | Controle total |
| `r-x` | Grupo (kali) | Ler, executar | Pode entrar e ver, **não pode modificar** |
| `r-x` | Outros | Ler, executar | Mesma coisa: só leitura, sem alterar |

**Linha 2 — `drwx------` (o diretório pai, representado por `..`)**

| Bloco | Quem | Permissões | Significado |
|---|---|---|---|
| `d` | — | — | É um diretório |
| `rwx` | Dono (kali) | Ler, escrever, executar | Controle total |
| `---` | Grupo | Nenhuma | Zero acesso |
| `---` | Outros | Nenhuma | Zero acesso |

Esse segundo caso é típico da pasta `home` de um usuário (`/home/kali`) — só o dono consegue acessar, o que faz sentido já que é onde ficam arquivos pessoais, histórico de comandos e configs sensíveis.

### 5.5.4 Por que isso importa em CyberSec

Durante reconhecimento (recon) de um sistema, vale a pena ficar de olho em:

```bash
-rwxrwxrwx   # QUALQUER usuário pode ler, escrever E executar → configuração perigosa
-rw-------   # só o dono lê/escreve → padrão esperado para arquivos sensíveis (chaves, senhas)
```

Exemplo real: uma chave privada SSH (`id_rsa`) **precisa** ter permissão `600` (equivalente a `-rw-------`). Se estiver mais aberta que isso, o próprio SSH recusa usar a chave — é um mecanismo de segurança do próprio sistema.

### 5.5.5 Convertendo para o formato numérico (usado no `chmod`)

Cada permissão individual tem um valor fixo:

| Permissão | Valor |
|---|---|
| `r` (read) | 4 |
| `w` (write) | 2 |
| `x` (execute) | 1 |
| `-` (nenhuma) | 0 |

Soma-se os valores de cada bloco:

```
rwx = 4 + 2 + 1 = 7
r-x = 4 + 0 + 1 = 5
r-x = 4 + 0 + 1 = 5

→ drwxr-xr-x  =  755
```

```
rwx = 4 + 2 + 1 = 7
--- = 0 + 0 + 0 = 0
--- = 0 + 0 + 0 = 0

→ drwx------  =  700
```

Esse número de 3 dígitos é o que você vai usar em comandos como `chmod 755 arquivo` ou `chmod 600 id_rsa` para alterar permissões diretamente pelo terminal.

* **Foco em CyberSec:** ao invadir ou auditar um sistema, procurar por arquivos com permissões `777` (leitura/escrita/execução liberada pra todo mundo) é um dos primeiros passos de reconhecimento — geralmente indica configuração errada e ponto de entrada em potencial.

-----

### Serve para criar uma pasta (diretório) nova no sistema.

````Bash
6. mkdir (Make Directory)
Serve para criar uma pasta (diretório) nova no sistema.
tryhackme@linux1:~$ mkdir ferramentas_loot

````
- Utilidade: Essencial para organizar o seu ambiente de trabalho durante um teste. Você pode criar uma pasta exclusiva para baixar seus scripts de enumeração ou para salvar os arquivos ("loot") que você capturou do alvo.

````Bash
7. rm (Remove)
Serve para deletar arquivos.
tryhackme@linux1:~$ rm todo.txt

````
- Atenção Máxima: O Linux não tem "Lixeira". Apagou com o rm, sumiu.

Pro Tip (Deletar pastas): O rm puro só apaga arquivos. Se você tentar apagar uma pasta, ele vai dar erro. Para apagar uma pasta e tudo o que estiver dentro dela de forma forçada, use a flag recursiva -rf:

````Bash
tryhackme@linux1:~$ rm -rf ferramentas_loot

````
- Foco em CyberSec: O comando rm (ou rm -rf) é muito utilizado na fase de pós-exploração para limpar os seus rastros (evitar que os administradores descubram que você invadiu a máquina apagando os scripts que você subiu).

