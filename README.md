# Ubuntu Automation

Ferramenta modular em **Bash** para automatizar tarefas administrativas e rotinas de manutenção em ambientes Ubuntu/Linux, por meio de uma interface interativa de terminal baseada em **Dialog**.

## Demonstração

As capturas abaixo mostram telas reais da interface do projeto.

| Menu principal | Gerenciamento de domínio |
|---|---|
| ![Menu principal](docs/screenshots/01-menu-inicial.jpg) | ![Gerenciamento de domínio](docs/screenshots/02-gerenciamento-dominio.jpg) |

| Seleção de repositório | Política USB |
|---|---|
| ![Seleção de repositório](docs/screenshots/03-selecao-repositorio.jpg) | ![Política USB](docs/screenshots/04-politica-usb.jpg) |

| Seleção de proxy |
|---|
| ![Seleção de proxy](docs/screenshots/05-selecao-proxy.jpg) |

## Funcionalidades

- Menu interativo em terminal com Dialog.
- Organização modular das rotinas administrativas.
- Gerenciamento de domínio.
- Configuração de estações Linux.
- Seleção de repositórios e configurações de proxy.
- Gerenciamento de políticas para dispositivos USB.
- Rotinas de atualização e manutenção do sistema.
- Registro de logs e apoio ao diagnóstico do ambiente.

## Tecnologias

- **Bash / Shell Script**
- **Ubuntu / Linux**
- **Dialog**
- **APT** e utilitários nativos do sistema

## Estrutura do projeto

```text
ubuntu-automation/
├── install.sh
├── menu.sh
├── lib/
├── modules/
├── config/
├── resources/
└── docs/
    └── screenshots/
```

## Requisitos

- Distribuição Ubuntu/Linux com gerenciador de pacotes APT.
- Permissões administrativas para executar operações que alterem configurações do sistema.
- Dependências de terminal utilizadas pelos módulos. O instalador prepara as dependências previstas no projeto.

## Instalação

Clone o repositório:

```bash
git clone https://github.com/italomatheus355/ubuntu-automation.git
cd ubuntu-automation
chmod +x install.sh
sudo ./install.sh
```

Consulte os módulos e as orientações do projeto antes de executar operações administrativas em uma estação de produção.

## Competências demonstradas

- Desenvolvimento de automações com Shell Script.
- Modularização e organização de código.
- Administração de ambientes Linux.
- Construção de interfaces interativas em terminal.
- Automatização de tarefas operacionais e de manutenção.
- Uso de controle de versão com Git e GitHub.

## Segurança e uso responsável

Antes da execução, revise os scripts e confirme se as operações são adequadas ao ambiente de destino. Utilize privilégios administrativos somente quando necessários.

Não publique senhas, tokens, chaves privadas, endereços internos, nomes de unidades, identificadores de equipamentos ou quaisquer outros dados operacionais sensíveis. As capturas de tela devem estar sanitizadas antes de serem adicionadas ao repositório público.

## Autor

**Italo Matheus**  
Desenvolvimento de Software | Automação com Shell Script | Administração Linux

[GitHub](https://github.com/italomatheus355) · [Repositório](https://github.com/italomatheus355/ubuntu-automation)
