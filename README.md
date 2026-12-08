# Ubuntu Automation

Ferramenta modular em **Bash** para automatizar tarefas administrativas e rotinas de manutenção em ambientes Ubuntu/Linux, com interface de terminal baseada em Dialog.

## Objetivo

Centralizar procedimentos recorrentes em uma estrutura organizada, reduzir tarefas manuais e tornar a execução das rotinas mais consistente e documentável.

## Recursos

- Menu interativo em terminal com Dialog.
- Organização modular por funcionalidades.
- Registro de logs.
- Diagnóstico básico do ambiente.
- Rotinas de atualização e manutenção de pacotes.
- Ferramentas de limpeza e reparo de pacotes.

## Tecnologias

- Bash / Shell Script
- Ubuntu / Linux
- Dialog
- APT e utilitários padrão do sistema

## Estrutura do projeto

```text
ubuntu-automation/
├── install.sh
├── menu.sh
├── lib/
├── modules/
├── config/
├── logs/
├── resources/
└── docs/
```

## Requisitos

- Sistema Ubuntu/Linux com APT.
- Permissão administrativa para instalar dependências e executar tarefas de manutenção.
- Dialog e utilitários básicos — o instalador verifica e instala os pacotes necessários por meio do APT.

## Instalação e execução

Clone o repositório e execute:

```bash
git clone https://github.com/italomatheus355/ubuntu-automation.git
cd ubuntu-automation
chmod +x install.sh
sudo ./install.sh
```

O instalador prepara as dependências e inicia o menu principal.

## Competências demonstradas

- Automação de tarefas administrativas com Shell Script.
- Organização modular de código.
- Administração de sistemas Linux.
- Uso de logs e diagnóstico para apoiar a manutenção.
- Criação de ferramentas interativas para terminal.

## Segurança

Revise os módulos antes de executar em ambientes importantes. O uso de privilégios administrativos deve ser restrito às operações que realmente precisam deles. Não armazene senhas, tokens, chaves privadas ou informações internas no repositório.

## Autor

**Italo Matheus**  
Desenvolvimento de Software · Automação e Infraestrutura

[GitHub](https://github.com/italomatheus355)
