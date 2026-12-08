# Ubuntu Automation

Ferramenta modular em **Bash** para automatizar tarefas administrativas e rotinas de manutenção em ambientes Ubuntu/Linux, por meio de uma interface interativa de terminal baseada em **Dialog**.

## Demonstração

As capturas reais da interface serão exibidas abaixo assim que os arquivos forem enviados para `docs/screenshots/`.

| Menu principal | Gerenciamento de domínio |
|---|---|
| ![Menu principal](docs/screenshots/menu-inicial.png) | ![Gerenciamento de domínio](docs/screenshots/gerenciamento-dominio.webp) |

| Seleção de distrito/proxy | Política USB |
|---|---|
| ![Seleção de distrito](docs/screenshots/selecao-distrito.webp) | ![Política USB](docs/screenshots/gerenciamento-usb.webp) |

![Configuração da estação](docs/screenshots/configuracao-proxy.webp)

## Funcionalidades

- Menu interativo em terminal com Dialog.
- Organização modular das rotinas administrativas.
- Gerenciamento de domínio e configuração de estações Linux.
- Seleção de repositórios e configurações de proxy.
- Gerenciamento de políticas para dispositivos USB.
- Rotinas de atualização e manutenção.
- Registro de logs e apoio ao diagnóstico.

## Tecnologias

- Bash / Shell Script
- Ubuntu / Linux
- Dialog
- APT e utilitários nativos do sistema

## Estrutura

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

## Instalação

```bash
git clone https://github.com/italomatheus355/ubuntu-automation.git
cd ubuntu-automation
chmod +x install.sh
sudo ./install.sh
```

## Competências demonstradas

- Automação de tarefas administrativas com Shell Script.
- Modularização e organização de código.
- Administração de ambientes Linux.
- Desenvolvimento de interfaces interativas em terminal.
- Controle de versão com Git e GitHub.

## Segurança

Revise os scripts antes da execução e utilize privilégios administrativos somente quando necessários. Não publique senhas, tokens, chaves privadas, endereços internos, nomes de unidades ou identificadores de equipamentos. Sanitize as capturas antes de publicá-las em um repositório público.

## Autor

**Italo Matheus**  
Desenvolvimento de Software | Automação com Shell Script | Administração Linux

[GitHub](https://github.com/italomatheus355) · [Repositório](https://github.com/italomatheus355/ubuntu-automation)
