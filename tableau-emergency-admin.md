# Tableau Emergency Admin

Skill para administradores do Tableau Server resolverem emergências de licença — especialmente o cenário onde uma licença menor substitui a principal e usuários são rebaixados em massa para `Unlicensed`.

**Triggers:** tableau unlicensed, licença tableau, usuários sem licença tableau, tableau viewer rebaixado, tableau licença caiu, restaurar role tableau, tableau emergency, tableau admin emergência, tableau 100 assentos, tableau assentos, tableau site role

---

## Contexto

O Tableau Server usa um modelo de licença por assento. Quando uma licença menor é aplicada (ex: 100 assentos no lugar de 1500), o servidor rebaixa automaticamente os usuários que excedem o limite para `Unlicensed`. **Quando a licença correta volta, o servidor NÃO restaura os roles automaticamente** — é necessário fazer isso manualmente via REST API.

---

## Autenticação

O Tableau Server usa **Personal Access Token (PAT)** para autenticação via API. O formato é:

```
tokenName: wolf_tableau  (ou o nome que o admin configurou)
tokenSecret: <secret>
```

Para autenticar:

```python
import urllib.request, json

def tableau_signin(host, token_name, token_secret, site=""):
    url = f"{host}/api/3.4/auth/signin"
    payload = json.dumps({
        "credentials": {
            "personalAccessTokenName": token_name,
            "personalAccessTokenSecret": token_secret,
            "site": {"contentUrl": site}
        }
    }).encode()
    req = urllib.request.Request(url, data=payload, method='POST')
    req.add_header('Content-Type', 'application/json')
    with urllib.request.urlopen(req) as resp:
        data = json.loads(resp.read())
        token = data['credentials']['token']
        site_id = data['credentials']['site']['id']
        return token, site_id
```

---

## Workflow de Emergência

### Passo 1 — Diagnóstico: quantos usuários estão Unlicensed?

```python
import urllib.request, xml.etree.ElementTree as ET

def list_unlicensed(host, token, site_id):
    # Busca total primeiro
    url = f"{host}/api/3.4/sites/{site_id}/users?filter=siteRole:eq:Unlicensed&pageSize=1"
    req = urllib.request.Request(url)
    req.add_header('x-tableau-auth', token)
    with urllib.request.urlopen(req) as resp:
        root = ET.fromstring(resp.read())
        ns = {'t': 'http://tableau.com/api'}
        total = int(root.find('t:pagination', ns).get('totalAvailable'))
    print(f"Total Unlicensed: {total}")
    return total
```

### Passo 2 — Coletar todos os usuários Unlicensed

```python
import csv

def fetch_all_unlicensed(host, token, site_id, output_file='/tmp/tableau_unlicensed.csv'):
    ns = {'t': 'http://tableau.com/api'}
    
    # Descobrir total
    url = f"{host}/api/3.4/sites/{site_id}/users?filter=siteRole:eq:Unlicensed&pageSize=1"
    req = urllib.request.Request(url)
    req.add_header('x-tableau-auth', token)
    with urllib.request.urlopen(req) as resp:
        root = ET.fromstring(resp.read())
        total = int(root.find('t:pagination', ns).get('totalAvailable'))

    pages = (total + 99) // 100
    print(f"Buscando {total} usuários em {pages} páginas...")

    with open(output_file, 'w', newline='') as f:
        writer = csv.writer(f)
        writer.writerow(['name', 'id', 'siteRole', 'lastLogin'])

        for page in range(1, pages + 1):
            url = f"{host}/api/3.4/sites/{site_id}/users?filter=siteRole:eq:Unlicensed&pageSize=100&pageNumber={page}"
            req = urllib.request.Request(url)
            req.add_header('x-tableau-auth', token)
            with urllib.request.urlopen(req) as resp:
                root = ET.fromstring(resp.read())
                for u in root.findall('.//t:user', ns):
                    writer.writerow([
                        u.get('name',''),
                        u.get('id',''),
                        u.get('siteRole',''),
                        u.get('lastLogin','')
                    ])
            print(f"  Página {page}/{pages}", end='\r')

    print(f"\nSalvo em {output_file}")
    return output_file
```

### Passo 3 — Analisar distribuição por lastLogin

```python
from datetime import datetime, timezone

def analyze_unlicensed(csv_file):
    from datetime import datetime, timezone
    import csv

    now = datetime.now(timezone.utc)
    buckets = {'90d': [], '1y': [], '2y': [], 'old': [], 'never': []}

    with open(csv_file) as f:
        for row in csv.DictReader(f):
            last = row['lastLogin']
            if not last:
                buckets['never'].append(row)
                continue
            dt = datetime.fromisoformat(last.replace('Z', '+00:00'))
            diff = (now - dt).days
            if diff <= 90:
                buckets['90d'].append(row)
            elif diff <= 365:
                buckets['1y'].append(row)
            elif diff <= 730:
                buckets['2y'].append(row)
            else:
                buckets['old'].append(row)

    print("=== DISTRIBUIÇÃO DE USUÁRIOS UNLICENSED ===")
    print(f"Ativos < 90 dias:      {len(buckets['90d']):>5}  ← restaurar AGORA")
    print(f"Ativos 90 dias-1 ano:  {len(buckets['1y']):>5}  ← restaurar")
    print(f"Inativos 1-2 anos:     {len(buckets['2y']):>5}  ← avaliar")
    print(f"Inativos > 2 anos:     {len(buckets['old']):>5}  ← deixar unlicensed")
    print(f"Nunca logaram:         {len(buckets['never']):>5}  ← ignorar")
    print(f"{'─'*43}")
    print(f"Total:                 {sum(len(v) for v in buckets.values()):>5}")

    return buckets
```

### Passo 4 — Restaurar usuários para Viewer em lote (paralelo)

```python
import json
from concurrent.futures import ThreadPoolExecutor, as_completed
import threading

def restore_to_viewer(host, token, site_id, users, role='Viewer', workers=10):
    """
    users: lista de dicts com chaves 'id' e 'name'
    role: 'Viewer' | 'Explorer' | 'Creator' (default: Viewer)
    workers: threads paralelas (default: 10)
    """
    lock = threading.Lock()
    success = [0]
    fail = [0]
    fail_list = []
    done = [0]
    total = len(users)

    def update_user(user):
        user_id = user['id'].strip()
        name = user['name'].strip()
        url = f"{host}/api/3.4/sites/{site_id}/users/{user_id}"
        data = json.dumps({"user": {"siteRole": role}}).encode()
        req = urllib.request.Request(url, data=data, method='PUT')
        req.add_header('x-tableau-auth', token)
        req.add_header('Content-Type', 'application/json')
        try:
            with urllib.request.urlopen(req, timeout=15) as resp:
                return (name, resp.status, None)
        except urllib.error.HTTPError as e:
            return (name, e.code, str(e))
        except Exception as e:
            return (name, 0, str(e))

    print(f"Restaurando {total} usuários para '{role}' ({workers} threads)...")

    with ThreadPoolExecutor(max_workers=workers) as executor:
        futures = {executor.submit(update_user, u): u for u in users}
        for future in as_completed(futures):
            name, status, err = future.result()
            with lock:
                done[0] += 1
                if status == 200:
                    success[0] += 1
                else:
                    fail[0] += 1
                    fail_list.append(f"{name} (HTTP {status}: {err})")
                if done[0] % 100 == 0 or done[0] == total:
                    print(f"  {done[0]}/{total} | OK: {success[0]} | Falha: {fail[0]}")

    print(f"\n✓ Concluído — Sucesso: {success[0]} | Falhas: {fail[0]}")
    if fail_list:
        with open('/tmp/tableau_restore_failed.txt', 'w') as f:
            f.write('\n'.join(fail_list))
        print(f"Falhas salvas em /tmp/tableau_restore_failed.txt")

    return success[0], fail[0], fail_list
```

### Passo 5 — Script completo de emergência (copiar e rodar)

```python
# ============================================================
# TABLEAU EMERGENCY RESTORE — copie, preencha e rode
# ============================================================

HOST        = "https://tableau.picpay.com"   # URL do servidor
TOKEN_NAME  = "wolf_tableau"                 # nome do PAT
TOKEN_SECRET = "SEU_TOKEN_AQUI"             # secret do PAT
SITE        = ""                             # "" = Default site

# 1. Autenticar
token, site_id = tableau_signin(HOST, TOKEN_NAME, TOKEN_SECRET, SITE)
print(f"Autenticado — site_id: {site_id}")

# 2. Coletar todos os Unlicensed
csv_file = fetch_all_unlicensed(HOST, token, site_id)

# 3. Analisar
buckets = analyze_unlicensed(csv_file)

# 4. Restaurar os ativos nos últimos 90 dias (ajuste o bucket conforme necessidade)
# Opções: buckets['90d'], buckets['1y'], buckets['2y']
restore_to_viewer(HOST, token, site_id, buckets['90d'], role='Viewer')

# Para restaurar também os ativos no último ano:
# restore_to_viewer(HOST, token, site_id, buckets['1y'], role='Viewer')
# ============================================================
```

---

## Guia Rápido — Passo a Passo para o Admin

1. **Gere um Personal Access Token (PAT)** no Tableau Server:
   - Menu do usuário → Configurações de conta → Personal Access Tokens → Criar token

2. **Confirme que a licença correta está ativa:**
   - Admin → Licenças → verifique que a licença de 1500 assentos está ativa

3. **Rode o script de emergência** (Passo 5 acima) — ele faz tudo: autentica, diagnostica e restaura

4. **Decida os grupos a restaurar** com base na análise de lastLogin:
   - `< 90 dias` → restaurar sempre (usuários ativos)
   - `90 dias – 1 ano` → restaurar (recomendado)
   - `> 1 ano` → avaliar com o gestor antes de restaurar

---

## Roles Disponíveis no Tableau Server

| Role | Descrição |
|------|-----------|
| `Viewer` | Só visualiza conteúdo publicado |
| `Explorer` | Visualiza e interage com views |
| `ExplorerCanPublish` | Explorer + pode publicar |
| `Creator` | Acesso completo de criação |
| `SiteAdministratorExplorer` | Admin com nível Explorer |
| `SiteAdministratorCreator` | Admin com nível Creator |
| `Unlicensed` | Sem acesso — não consome assento |

---

## Prevenção — Boas Práticas

- **Monitore licenças ativamente:** Admin → Licenças → configure alertas de expiração
- **Backup semanal dos roles:** exporte CSV de usuários todo mês como baseline de referência
- **Documente o PAT de emergência:** guarde o token em cofre (ex: 1Password, Vault) com acesso para toda a equipe de admins
- **Teste em homologação primeiro** quando for aplicar novos roles em lote

---

## Referências

- [Tableau REST API — Update User](https://help.tableau.com/current/api/rest_api/en-us/REST/rest_api_ref_users_and_groups.htm#update_user)
- [Tableau REST API — Query Users in Site](https://help.tableau.com/current/api/rest_api/en-us/REST/rest_api_ref_users_and_groups.htm#query_users_in_site)
- [Tableau Personal Access Tokens](https://help.tableau.com/current/server/en-us/security_personal_access_tokens.htm)
