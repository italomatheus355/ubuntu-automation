# Ubuntu Automation

Ferramenta modular desenvolvida em **Bash** para automatizar tarefas administrativas e rotinas de manutenção em ambientes Ubuntu/Linux, por meio de uma interface interativa de terminal baseada em **Dialog**.

O projeto reúne operações recorrentes de administração de estações Linux em um menu organizado por módulos, buscando reduzir tarefas manuais, padronizar procedimentos e facilitar a execução das rotinas técnicas.

## Demonstração

As capturas abaixo apresentam a interface real do projeto. As imagens serão exibidas assim que os arquivos correspondentes forem adicionados à pasta `docs/screenshots/`.

| Menu principal | Gerenciamento de domínio |
|---|---|
| ![Menu principal](docs/screenshots/menu-inicial.png) | ![Gerenciamento de domínio](docs/screenshots/gerenciamento-dominio.webp) |

| Seleção de distrito/proxy | Política de dispositivos USB |
|---|---|
| ![Seleção de distrito](docs/screenshots/selecao-distrito.webp) | ![Política USB](docs/screenshots/gerenciamento-usb.webp) |

| Configuração da estação |
|---|
| ![Configuração da estação](docs/screenshots/configuracao-proxy.webp) |

## Funcionalidades

- Interface interativa em terminal utilizando Dialog.
- Organização modular das rotinas administrativas.
- Gerenciamento de domínio.
- Configuração de estações Linux.
- Seleção de repositórios e configurações de proxy.
- Gerenciamento de políticas para dispositivos USB.
- Rotinas de atualização e manutenção do sistema.
- Registro de logs e apoio ao diagnóstico do ambiente.

> A disponibilidade de cada rotina depende dos módulos e das configurações presentes na versão instalada.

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
├── logs/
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
```

Dê permissão de execução ao instalador e execute-o:

```bash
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

Este projeto foi desenvolvido para apoiar atividades administrativas em ambientes Linux. Antes da execução, revise os scripts e confirme se as operações são adequadas ao ambiente de destino. Utilize privilégios administrativos somente quando necessários.

Não publique senhas, tokens, chaves privadas, endereços internos, nomes de unidades, identificadores de equipamentos ou quaisquer outros dados operacionais sensíveis. As capturas de tela devem estar sanitizadas antes de serem adicionadas ao repositório público.

## Autor

**Italo Matheus**  
Desenvolvimento de Software | Automação com Shell Script | Administração Linux

[GitHub](https://github.com/italomatheus355) · [Repositório](https://github.com/italomatheus355/ubuntu-automation)
