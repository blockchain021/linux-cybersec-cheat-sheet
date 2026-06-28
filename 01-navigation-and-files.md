## Levando em consideração estudos do THM (Linux Fundamentals Part 1)

O Linux não é apenas um sistema operacional isolado, mas sim um termo guarda-chuva para vários sistemas baseados em **UNIX**. Por ser open-source, ele é extremamente leve e modular (o Ubuntu Server, por exemplo, consegue rodar liso com apenas 512MB de RAM).

Na área de segurança e no mundo real, você vai trombar com o Linux controlando:
* **Infraestrutura Web:** A esmagadora maioria dos servidores e sites que você ataca ou defende.
* **Sistemas Embarcados:** Painéis de carros, roteadores e dispositivos IoT.
* **PoS (Point of Sale):** Caixas registradoras e terminais de pagamento.
* **Sistemas Críticos:** Controladores de semáforos e sensores industriais.

---

## Primeiros Passos no Terminal (A Base de Tudo)

Muitas vezes, ao conseguir acesso a uma máquina Linux durante um Pentest, você **não terá uma interface gráfica (GUI)**. Todo o seu trabalho será puramente baseado em texto através do **Terminal**.

### Comandos de Reconhecimento Inicial

| Comando | O que faz | Exemplo Prático | Aplicação em CyberSec |
| :--- | :--- | :--- | :--- |
| **`whoami`** | Mostra o usuário atual logado. | `whoami` | Saber o seu nível de privilégio atual no alvo (ex: se você é usuário comum ou `root`). |
| **`echo`** | Printa um texto na tela (como o `print` do Python). | `echo "Hello Friend!"` | Usado para exibir mensagens em scripts ou testar variáveis de ambiente. |

> 💡 **Nota de Sintaxe:** Ao usar o `echo`, se o seu texto tiver espaços, envolva-o sempre em aspas duplas: `echo "Texto com espaco"`. Se for uma palavra única, as aspas são opcionais.

---

## Interagindo com o Sistema de Arquivos

Para se mover pelo sistema alvo de forma eficiente sem se perder, quatro comandos formam a sua base de movimentação:

### 1. `pwd` (Print Working Directory)
Garante que você saiba exatamente onde está pisando no mapa do sistema operacional.
```bash
tryhackme@linux1:~/Documents$ pwd
/home/ubuntu/Documents

````
- Utilidade: Se você achar um diretório importante, use o pwd para pegar o caminho absoluto exato para conseguir voltar ali depois via cd /caminho/completo.

tryhackme@linux1:~$ ls
'Important Files'  'My Documents'   Notes   Pictures

Pro Tip: Você pode listar o conteúdo de outra pasta sem precisar ir até ela: ls /var/log/.
