# Guia de Consulta: Linux & Bash para Cibersegurança 🛡️

[![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://www.linux.org/)
[![Debian](https://img.shields.io/badge/Debian-A81D33?style=for-the-badge&logo=debian&logoColor=white)](https://www.debian.org/)
[![Security](https://img.shields.io/badge/Security-000000?style=for-the-badge&logo=git&logoColor=white)](https://github.com/)

Um repositório pessoal e altamente organizado, desenvolvido para documentar comandos essenciais de Linux, técnicas de *scripting* em Bash e conceitos de redes. Criado especificamente para estudos em Cibersegurança, laboratórios de *pentest* (CTFs) e tarefas diárias de administração de sistemas.

---

## 📂 Estrutura do Repositório

Abaixo está o mapa deste repositório. Cada arquivo contém exemplos práticos de uso, aplicações focadas em segurança e a explicação das *flags* mais importantes.

| Arquivo | Descrição | Foco Principal |
| :--- | :--- | :--- |
| 📁 [01-navigation-and-files.md](./01-navigation-and-files.md) | Navegação e manipulação do sistema de arquivos | `cd`, `ls -la`, `cat`, `mkdir`, `rm` |
| 📁 [02-system-administration.md](./02-system-administration.md) | Escalonamento de privilégios e gestão de processos | `sudo`, `chmod`, `chown`, `ps aux`, `id` |
| 📁 [03-package-management-debian.md](./03-package-management-debian.md) | Controle de pacotes baseados em Debian (Kali/Ubuntu) | `apt update`, `apt install -y`, `dpkg` |
| 📁 [04-networking-and-recon.md](./04-networking-and-recon.md) | Reconhecimento e análise de redes | `ip a`, `ping`, `nmap -sV`, `ss -tlnp` |
| 📁 [05-bash-scripting-and-automation.md](./05-bash-scripting-and-automation.md) | Redirecionamento de saída e scripts de automação | `|` (pipes), `>`, `>>`, `for loops` |

---

## 🎯 Regras de Ouro dos Laboratórios

1. **Entenda antes de executar:** Nunca rode um comando usando `sudo` se você não entender perfeitamente o que as suas *flags* fazem.
2. **Documente tudo:** Sempre que descobrir um comando novo, um caminho de arquivo oculto ou uma *flag* útil durante um CTF, documente neste repositório.
3. **Isole seus ambientes:** Máquinas e ambientes dedicados a laboratórios (ex: Kali Linux) devem ser usados estritamente para testes de segurança e educação, nunca para logar em contas ou salvar credenciais pessoais.

---

## 🚀 Próximos Passos (To-Do)
- [ ] Adicionar comandos avançados de Docker voltados para laboratórios de vulnerabilidade.
- [ ] Documentar filtros essenciais de linha de comando para análise de tráfego com Wireshark / tshark.
- [ ] Criar um script Bash customizado para automação de varredura (ping/nmap) em múltiplos alvos.

---
*Criado e mantido como parte da minha jornada de estudos em Cibersegurança e Administração de Sistemas.*
