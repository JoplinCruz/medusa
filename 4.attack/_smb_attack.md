# Ataque SMB com Medusa — anexo técnico

**Alvo:** 192.168.122.201 (Metasploitable 2)  
**Serviço:** SMB / TCP 139 e 445 — Samba 3.0.20-Debian  
**Atacante:** Kali Linux — 192.168.122.215  
**Ferramenta:** Medusa 2.3 (módulo `smbnt`)  
**Data das evidências:** 02/12/2026 (horário -0500)  
**Escopo:** teste autorizado em laboratório isolado; credenciais fictícias.

---

## 1. Objetivo

Demonstrar a enumeração de usuários, shares e política de senha de um serviço SMB/Samba e o uso de **password spraying** — uma senha comum testada contra muitas contas — para obter credenciais válidas, validando o acesso com `smbclient`.

O objetivo **não** é explorar uma vulnerabilidade de software do Samba nem demonstrar escalada de privilégios. O foco é autenticação: credenciais fracas, ausência de bloqueio e configuração permissiva. O laboratório mostra que um ataque pode funcionar sem *exploit*; ele só exige credenciais e abertura para tentativas.

---

## 2. Conceitos de SMB

O SMB (Server Message Block) é um protocolo de compartilhamento de arquivos, impressoras e comunicação entre sistemas, originalmente associado à Microsoft e implementado no Linux/Unix pelo Samba. Ele opera principalmente sobre TCP 445 (SMB direto) e, em ambientes legados, sobre TCP 139 via NetBIOS. A autenticação pode usar NTLM (LM/NTLMv1/NTLMv2) ou Kerberos em domínios; o SMB também negocia assinatura de mensagem e níveis de segurança.

Por que o SMB é um alvo clássico:

- expõe shares e credenciais;
- permite enumerar usuários, grupos, SIDs e políticas (por exemplo, `enum4linux`);
- historicamente teve vulnerabilidades graves em SMBv1 (ex.: MS17-010/EternalBlue);
- em configurações mal feitas, shares anônimos, compartilhamentos administrativos e senhas fracas facilitam a entrada.

No alvo, o Samba 3.0.20 (Debian) responde em 139/445. A enumeração mostrou o workgroup `WORKGROUP`, o computador `METASPLOITABLE`, 36 contas, shares `print$`, `tmp`, `opt`, `IPC$` e `ADMIN$`, e uma política de senha com mínimo de 5 caracteres, complexidade desabilitada e nenhum limite de bloqueio de conta.

> **Nota:** “ADMIN$ - Access Allowed” na saída do Medusa indica que a sessão SMB conseguiu acessar o compartilhamento `ADMIN$`. Em um domínio Windows, isso poderia sugerir privilégios elevados; em um host Samba em workgroup, **não** deve ser interpretado automaticamente como “Domain Admin”. O achado relevante é o acesso ao share administrativo sem controles efetivos e o uso de credenciais fracas. A escalada de privilégios não foi demonstrada.

---

## 3. Enumeração com enum4linux

Comando:

```bash
sudo enum4linux -a 192.168.122.201 | tee output.txt
```

- `-a` executa todos os módulos de enumeração disponíveis.
- `tee` salva a saída no terminal e em `output.txt`, preservando evidência.

**Principais achados** (`report/2.enum/enum-04.txt`):

- Workgroup/domain: `WORKGROUP`; computador: `METASPLOITABLE`; OS: Samba 3.0.20-Debian.
- 36 contas listadas, incluindo `root`, `msfadmin`, `user`, `ftp`, `service`, `postgres`, `mysql`, `tomcat55`, `sys`, `bin`, `daemon`, etc.
- Shares:
  - `print$` — denied;
  - `tmp` — mapping OK, listing OK, writing N/A (listável, sem escrita confirmada);
  - `opt` — denied;
  - `IPC$` e `ADMIN$` — N/A.
- Política de senha:
  - mínimo de 5 caracteres;
  - histórico nenhum;
  - idade máxima não definida;
  - complexidade desabilitada (`000000`);
  - limite de bloqueio de conta: **none**;
  - contagem de bloqueio reiniciada em 30 minutos;
  - duração de conta bloqueada: 30 minutos.
- RID cycling descobriu o SID `S-1-5-21-1042354039-2475377354-766472396` e listou contas/grupos (por exemplo, `Administrator`, `Domain Admins`, `Domain Users`, `root`, `daemon`).
- Nenhuma impressora retornada.

**Interpretação:** a enumeração forneceu os nomes de usuário e mostrou que a política não impede tentativas repetidas. O share `tmp` acessível é um risco separado (possível exposição de dados); o material não o explorou por estar fora do escopo. Em um teste real, seria importante avaliar o conteúdo e as permissões com autorização e mínimo necessário.

**Evidência:** `report/2.enum/enum-04.txt`; `report/2.enum/screenshots/2026-12-01_12-41.png`.

---

## 4. Wordlists

### 4.1 Usuários — `users.lst` (14 contas)

```text
root
msfadmin
user
sys
www-data
mysql
postfix
tomcat55
sync
syslog
service
list
irc
ftp
```

São 14 das 36 contas descobertas. A seleção reduz ruído e prioriza contas prováveis de login. Em um ambiente real, a lista deveria vir do diretório/AD com autorização e respeitar contas de serviço que não devem ser testadas.

### 4.2 Senhas — `passwords_smb.lst` (18 senhas)

```text
123456
admin
ftp
irc
list
msfadmin
mysql
password
postfix
root
service
sync
sys
syslog
tomcat55
user
welcome123
www-data
```

Essa lista é uma combinação de:

- senhas numéricas comuns (`123456`);
- nomes de conta/serviço (`admin`, `ftp`, `list`, `msfadmin`, `mysql`, `postfix`, `root`, `service`, `sync`, `sys`, `syslog`, `tomcat55`, `user`, `www-data`);
- senhas de primeira aproximação corporativa (`password`, `welcome123`).

A presença dos nomes de usuário é o que permite os acertos “senha = usuário”. A lista é curta de propósito: para *spraying*, muitas senhas e muitos usuários aumentam o volume e o risco de bloqueio; poucas senhas bem escolhidas contra muitos usuários é a hipótese do *spraying*.

> **Nota:** o material original menciona relatórios da Nordpass e Have I Been Pwned sobre senhas comuns. São referências de contexto, não uma prova de que exatamente essas senhas estejam em todos os ambientes. Em um teste real, a lista deve ser construída com base em política, vazamentos autorizados e inteligência sobre a organização.

---

## 5. Estratégia: password spraying

**Força bruta clássica:** muitas senhas contra uma conta. **Password spraying:** uma senha contra muitas contas. O objetivo do *spraying* é evitar o bloqueio por conta: se o sistema bloqueia após N falhas para o mesmo usuário, testar 1 senha em 14 contas gera no máximo 1 falha por conta por rodada. Repetindo com outras senhas, o atacante cobre várias credenciais sem disparar o limite de cada conta (se a política for por conta e não por IP/global).

Correção conceitual importante: o *spraying* não “impede que o IP seja bloqueado”. Ele também pode ser detectado/bloqueado por limites por IP, por volume, por distribuição de falhas entre contas e por correlação. A vantagem é reduzir o risco de bloqueio **por conta**; a defesa adequada observa o padrão distribuído.

No laboratório, a enumeração mostrou “Account Lockout Threshold: None”. Isso tornou o *spraying* viável: não havia bloqueio por conta para interromper o teste. Mesmo com esse limite, uma política por IP/global ainda poderia conter o ataque; o material não mostra esse limite sendo atingido.

---

## 6. Comando executado

```bash
while read password; do
  medusa -h 192.168.122.201 \
    -U users.lst \
    -p "$password" \
    -M smbnt \
    -t 2 \
    -v 4 \
    -b
done < passwords_smb.lst
```

| Parâmetro | Significado |
|---|---|
| `-U users.lst` | 14 usuários por rodada |
| `-p "$password"` | Uma senha por rodada (vindas do arquivo) |
| `-M smbnt` | Módulo SMB (SMBv1-3, assinatura, LM/NTLM/NTLMv2) |
| `-t 2` | 2 testes concorrentes, reduzindo carga/ruído |
| `-v 4` | Mostra mensagens de “ACCOUNT FOUND” |
| `-b` | Suprime o banner da Medusa |

O laço lê cada linha de `passwords_smb.lst` e executa o Medusa com aquela senha. Cada rodada testa a senha contra os 14 usuários. Com 18 senhas, o máximo é 18 × 14 = 252 testes de credencial. O laço não para no primeiro acerto; continua. Em uma execução real, `-f`/`-F` (parar após o primeiro acerto, por host/globalmente) ou verificação de resultado pode ser usada, dependendo do objetivo.

> **Nota de sintaxe:** o comando original usava `-p $password` sem aspas. A versão acima usa `"$password"` para preservar espaços/quebra de linha e evitar interpretação de glob. Para senhas com espaços, o correto é quote; para a maioria das senhas sem espaços, o resultado é o mesmo.

---

## 7. Resultado

Arquivo: `report/4.attack/smb/smb-result.txt`

```text
2026-12-02 12:29:14 ACCOUNT FOUND: [smbnt] Host: 192.168.122.201 User: msfadmin Password: msfadmin [SUCCESS (ADMIN$ - Access Allowed)]
2026-12-02 12:29:18 ACCOUNT FOUND: [smbnt] Host: 192.168.122.201 User: user Password: user [SUCCESS (ADMIN$ - Access Allowed)]
```

| Usuário | Senha | Mensagem |
|---|---|---|
| `msfadmin` | `msfadmin` | `ADMIN$ - Access Allowed` |
| `user` | `user` | `ADMIN$ - Access Allowed` |

Dois acertos. Os dois são “senha = usuário” e foram encontrados em 12:29:14 e 12:29:18, quatro segundos de diferença. Os logs consolidados não permitem determinar se ambos caíram na mesma rodada ou em rodadas consecutivas; o importante é que cada senha era igual ao nome do respectivo usuário. A mensagem indica acesso ao share `ADMIN$`; como explicado, isso não equivale automaticamente a administrador de domínio, mas é um achado de configuração/permissões.

---

## 8. Validação com smbclient

O material registra:

```bash
smbclient //192.168.122.201/ADMIN$ \
  -U "WORKGROUP\user" \
  [--option='client min protocol=NT1']
```

Resultado esperado/registrado: **login successful**.

O `smbclient` validou o par `user`/`user` no share `ADMIN$` (o mesmo share citado no sucesso do Medusa). O parâmetro opcional `--option='client min protocol=NT1'` é um ajuste de compatibilidade para SMB antigo; em ambientes modernos, não é recomendado e pode reduzir segurança. O ponto da validação é o login, não o protocolo forçado.

> **Nota:** se o share/`-U` differir no ambiente real, ajuste para o domínio/workgroup e o share corretos. Em workgroup, o formato `WORKGROUP\user` é uma convenção; em domínio, seria `DOMAIN\user` ou `user@domain`.

---

## 9. Interpretação

1. **Spraying funcionou porque as senhas eram os próprios nomes de usuário.** A lista `passwords_smb.lst` continha `msfadmin`, `user`, `root`, etc. Não houve necessidade de explorar vulnerabilidade do SMB.
2. **Ausência de bloqueio de conta.** A política SMB mostrou “Account Lockout Threshold: None”. Isso permitiu repetir rodadas sem que o alvo interrompesse as contas.
3. **Configuração permissiva.** O share `tmp` foi listável; `ADMIN$`/`IPC$` existem; a assinatura de mensagem está desabilitada (ver `enum-02`: `message_signing: disabled (dangerous, but default)`). Isso é independente da força bruta e amplia o risco.
4. **SMB legado.** Samba 3.0.20 e NTLM/SMBv1 são tecnologias antigas. A versão e o protocolo são riscos próprios; a mitigação inclui desativar SMBv1, atualizar e exigir assinatura.
5. **Silêncio não é garantia.** O *spraying* pode ser mais difícil de detectar que tentativas concentradas em uma conta, mas não é indetectável: monitorar muitos usuários com poucas tentativas cada, a mesma senha e um mesmo IP/intervalo é possível. A afirmação de que “não gera alerta” do material original é generalização demais.
6. **Impacto.** O acesso validado é a conta SMB e, potencialmente, shares. O material não demonstrou leitura/escrita de dados sensíveis. Em ambiente real, o impacto depende das permissões e do conteúdo; `ADMIN$` acessível e `tmp` listável merecem investigação.

---

## 10. Mitigação recomendada

- **Desativar SMBv1** e protocolos/níveis antigos não necessários; manter SMB signing habilitado/exigido.
- **Restringir 139/445** por firewall/segmentação; não expor SMB à internet nem a redes não confiáveis.
- **Desabilitar sessões nulas**, compartilhamentos administrativos desnecessários e `IPC$` fora do necessário.
- **Senhas longas/únicas**; *LAPS* para contas de serviço; bloqueio de conta com *backoff* cuidadoso (evitar DoS).
- **Patch/mitigação** do Samba/Windows; auditoria de shares e permissões; menor privilégio.
- **Monitorar** eventos de logon/logoff (4624/4625), acessos a shares (5140/5145), falhas NTLM e padrões de *spraying* (muitos usuários, poucas tentativas por conta, mesma senha).
- **MFA/credenciais federadas** onde possível; em AD, políticas robustas e gestão de credenciais privilegiadas. (SMB puro não traz MFA nativo; MFA é aplicado via AD/IdP/gateway de acesso.)
- **Política de senhas alinhada a NIST SP 800-63B:** comprimento, verificação contra vazamentos, sem rotação obrigatória sem motivo; bloqueio e *rate limiting* bem desenhados.
- **Reteste** após as correções, com o mesmo laço (em ambiente controlado) para confirmar que os acertos desaparecem.

---

## 11. Evidência e reprodução

**Arquivos:**

- `report/4.attack/smb/smb-result.txt` — dois acertos.
- `report/4.attack/smb/screenshots/2026-12-02_12-19.png` — laço `while read`, parâmetros e anotações.
- `report/4.attack/smb/screencasts/screencast-attack-smb.gif` — screencast do ataque.
- `report/2.enum/enum-04.txt` — enumeração de usuários/shares/política.
- `report/2.enum/enum-02.txt` — detecção de serviços e `message_signing disabled`.

**Reprodução (laboratório autorizado):**

```bash
# 1) enumerar
sudo enum4linux -a 192.168.122.201 | tee output.txt

# 2) gerar/limpar a lista de usuários (exemplo)
#    users.lst deve conter as contas relevantes, uma por linha

# 3) spraying
while read password; do
  medusa -h 192.168.122.201 \
    -U users.lst -p "$password" \
    -M smbnt -t 2 -v 4 -b
done < passwords_smb.lst

# 4) validar
smbclient //192.168.122.201/ADMIN$ -U "WORKGROUP\user"
```

**Observações de fidelidade:**

- As capturas às vezes mostram `192.168.122.281`; os logs e o alvo efetivo são `192.168.122.201`.
- O comando original usava `-v4` sem espaço; a versão acima usa `-v 4`, equivalente.
- O material original dizia “uma mesma senha para um cem número de usuários”; o correto é “uma senha para um conjunto de usuários”, não necessariamente “cem”.
- O material original dizia que o *spraying* “não gera alerta”; isso é uma generalização. Ele pode ser mais discreto, mas é detectável por padrões de volume/distribuição.

---

## 12. Conclusão do anexo

O SMB foi o serviço que melhor ilustrou o *password spraying*: a enumeração forneceu os nomes de usuário e a política fraca, e a lista curta de senhas — incluindo os próprios nomes de conta — resultou em dois acertos validados. A lição de defesa é igual à do FTP, mas com um peso extra: **SMB legado, sem assinatura, com shares amplos e política de senha fraca é um alvo especialmente favorável**. Remover serviços desnecessários, atualizar, exigir SMB signing, restringir portas, usar senhas longas/únicas e monitorar padrões de *spraying* reduz o risco de forma significativa. E, como no FTP, a força bruta não é a única falha: a configuração e a política de credenciais são a causa.
