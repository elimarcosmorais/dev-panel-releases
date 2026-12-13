# Dev Panel

> Painel web de hospedagem para quem administra uma VPS Ubuntu: um único binário, com a interface embutida e os dados num SQLite próprio.

![Tela Início do Dev Panel: uso de CPU, memória e disco, aplicativos instalados e tráfego de rede](inicio.png)

Este repositório guarda as versões do Dev Panel. Cada
[release](https://github.com/elimarcosmorais/dev-panel-releases/releases) traz o binário
`dev-panel-<versão>-linux-amd64`, o `dev-panel-<versão>-linux-amd64.sha256` que o confere e as
notas da versão. O código não fica aqui.

## Requisitos

- Ubuntu, com systemd
- Processador `amd64` (`uname -m` responde `x86_64`)
- Acesso de root (`sudo`)
- `curl`

## Instalar

Na VPS, descubra a última versão e baixe o binário e o `.sha256` dela:

```bash
VERSAO=$(curl -fsSL https://api.github.com/repos/elimarcosmorais/dev-panel-releases/releases/latest | grep -om1 '"tag_name": *"v[^"]*"' | cut -d'"' -f4 | cut -c2-)
echo "Dev Panel ${VERSAO}"
curl -fsSLO https://github.com/elimarcosmorais/dev-panel-releases/releases/download/v${VERSAO}/dev-panel-${VERSAO}-linux-amd64
curl -fsSLO https://github.com/elimarcosmorais/dev-panel-releases/releases/download/v${VERSAO}/dev-panel-${VERSAO}-linux-amd64.sha256
```

Confira o que baixou:

```bash
sha256sum -c dev-panel-${VERSAO}-linux-amd64.sha256
```

Só siga se a resposta for `dev-panel-<versão>-linux-amd64: OK`. Qualquer outra quer dizer que o
arquivo chegou cortado ou alterado: apague-o e baixe de novo.

Instale:

```bash
chmod +x dev-panel-${VERSAO}-linux-amd64
sudo ./dev-panel-${VERSAO}-linux-amd64 install
```

O `install` põe o painel para rodar como serviço do systemd, sorteia a porta e a entrada de
segurança, libera a porta no `ufw` quando ele está ativo e cria o administrador. No fim, ele
mostra o acesso:

```
Dev Panel <versão> installed: dev-panel.service and dev-panel-agent.service are running
url: https://<IP>:<porta>/<entrada>
e-mail: admin@dev-panel.local
password: <senha>
manage it with: sudo devpanel
```

**A senha aparece só essa vez: guarde-a antes de fechar o terminal.** A URL volta a qualquer
momento pelo menu `sudo devpanel`, que também define uma senha nova.

Abra a URL no navegador. O painel só atende por HTTPS e começa com um certificado que ele mesmo
gera, então o navegador avisa na primeira visita. Se a página não abrir, libere a porta também no
firewall do provedor da VPS.

## Atualizar

**Pelo painel:** abra **Configurações › Sobre**. "Verificar atualizações" mostra a última versão e
as novidades dela, e "Atualizar" faz uma cópia do painel nos destinos do backup que estiverem
ligados, baixa a versão nova, confere o arquivo pelo `.sha256` e reinicia os serviços. A página
recarrega sozinha quando o painel volta.

O painel também procura a versão nova uma vez por dia e avisa na barra lateral. A chave "Procurar
atualizações", em Configurações › Global › Servidor, liga e desliga essa procura.

**Pelo terminal:** repita os comandos de [Instalar](#instalar). Eles baixam e conferem a última
versão, e o `install`, numa máquina que já tem o painel, troca o binário e os serviços e reinicia.
A versão 0.1.0 ainda não tem a aba Sobre: a partir dela, atualize assim.

Das duas formas, os dados, a porta, a entrada de segurança e os usuários ficam como estão, e
nenhuma senha nova é gerada.

Para ver a versão instalada, antes e depois:

```bash
dev-panel version
```

## Depois de instalar

`sudo devpanel` abre o menu do painel no terminal: inicia, para e reinicia os serviços, mostra o
acesso, o estado e os logs, e troca o e-mail, a senha, a porta e a entrada de segurança.
