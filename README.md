# CheckUser DT + Void Pro+ com Cloudflare Tunnel

Instalador de um **CheckUser SSH em Python** para **DTunnel** e **Void Pro+**, com túnel **Cloudflare** e um painel de gerenciamento no terminal (`check`).

Não precisa de Go nem de binário externo para o CheckUser: só Python 3.6+ e a biblioteca padrão.

---

## ✨ Recursos

- Conta as **sessões SSH/Dropbear abertas no momento**, sem cadastro de aparelhos
- Retorna limite, vencimento, dias restantes e conexões
- Lê os limites do `usuarios.db` (formato SSHPlus) sem alterar o arquivo
- Cria um link público `*.trycloudflare.com`, sem domínio nem certificado
- Roda como serviço `systemd`, com reinício automático

---

## 📦 Requisitos

- VPS com **Debian/Ubuntu**, `systemd` e `curl`
- Acesso **root**
- Arquivo de limites existente (padrão: `/root/usuarios.db`), uma linha por usuário:

```text
joao 1
maria 2
```

---

## 🚀 Instalação

```bash
bash <(curl -sL https://raw.githubusercontent.com/Willapela/checkuser-dt-cloudflare/main/install-checkuser.sh)
```

Depois, digite `check` para ver os links.

> **Atenção:** o instalador encerra o processo que estiver usando a porta escolhida (padrão `2052`) e desativa os serviços antigos `checkuser`, `checkuser-go` e `checkuser-min`.

### Opções

| Variável | Padrão | Descrição |
|---|---|---|
| `PORT` | `2052` | Porta do CheckUser |
| `LIMITS_DB` | `/root/usuarios.db` | Arquivo de limites (caminho sem espaços) |

```bash
PORT=8080 LIMITS_DB=/root/limites.db bash <(curl -sL https://raw.githubusercontent.com/Willapela/checkuser-dt-cloudflare/main/install-checkuser.sh)
```

O painel `check` sempre exibe a porta `2052`, mesmo que você instale em outra.

---

## 🔗 URLs

**Void Pro+**

```text
https://SEU-LINK.trycloudflare.com/check?user={username}&uuid={uuid}&hwid={hwid}
```

**DTunnel**: use o link exibido em `LINK PÚBLICO / DTUNNEL` no painel.

### Rotas

| Rota | Função |
|---|---|
| `/check/<usuario>` | Consulta pelo caminho |
| `/check/<usuario>/<device>` | Igual à anterior (`device` é ignorado) |
| `/check?user=<usuario>` | Consulta por parâmetro (`username`, `login` e `u` também valem) |
| `/health` | Estado do serviço |

### Exemplo de resposta

```json
{
 "id": 1001,
 "username": "joao",
 "expiration_date": "31/01/2027",
 "expiration_days": 37,
 "limit_connections": 1,
 "count_connections": 0
}
```

| Situação | Comportamento |
|---|---|
| Usuário fora do arquivo de limites | Limite `1` |
| Conta sem vencimento | `31/12/2099` |
| Conta vencida | `0` dias |
| Usuário inexistente ou de sistema (UID < 1000) | Erro `404` |
| Nome de usuário inválido | Erro `400` |

---

## 🛠️ Painel `check`

| Opção | Ação |
|---|---|
| `1` | Iniciar serviços |
| `2` | Parar serviços |
| `3` | Reiniciar e gerar novo link |
| `4` | Status detalhado |
| `5` | Ver logs do Cloudflare |
| `6` | Atualizar tela e links |
| `7` | Remover CheckUser e túnel |
| `0` | Sair |

---

## 🧪 Teste na VPS

```bash
curl http://127.0.0.1:2052/health
curl http://127.0.0.1:2052/check/joao
```

---

## 📁 Arquivos

| Item | Caminho |
|---|---|
| CheckUser | `/usr/local/lib/check-dt-voidpro/checkuser.py` |
| Serviço | `/etc/systemd/system/check-dt-voidpro.service` |
| Serviço do túnel | `/etc/systemd/system/check-dt-voidpro-tunnel.service` |
| Log do túnel | `/var/log/check-dt-voidpro-tunnel.log` |
| Painel | `/usr/local/bin/check` |

---

## 🔄 Atualizar

Execute novamente o comando de instalação (com as mesmas variáveis, se tiver usado). O link do túnel muda.

## ❌ Desinstalar

Digite `check` e escolha a opção `7`. O `usuarios.db`, o SSHPlus, o Python e o `cloudflared` são mantidos.

---

## ⚠️ Avisos

- O link do **Quick Tunnel** é temporário e muda quando o serviço reinicia. Atualize a URL no app.
- A API **não tem autenticação** e escuta em `0.0.0.0`: quem souber o endereço e um nome de usuário consegue consultar os dados dele.
- Se o Cloudflare falhar, o CheckUser continua acessível por `http://IP_DA_VPS:PORTA`.
