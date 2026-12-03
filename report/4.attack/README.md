# Ataques com Medusa — índice e resumo

Esta pasta reúne a execução dos três ataques de credenciais do laboratório: **FTP**, **SMB** e **formulário web**. Os textos detalhados estão nos anexos `_ftp_attack.md`, `_smb_attack.md` e `_web_attack.md`; os arquivos `*-result.txt` contêm as saídas brutas; as pastas `screenshots/` e `screencasts/` guardam as evidências visuais.

---

## 1. Visão geral

| Serviço | Módulo Medusa | Listas | Estratégia | Acertos | Validação | Resultado principal |
|---|---|---|---|---|---|---|
| FTP (21) | `ftp` | `users.lst` (14) × `passwords.lst` (1.723) | Força bruta | 4 | Login FTP interativo (`230`) | `msfadmin`, `user`, `service`, `ftp/10foot` |
| SMB (139/445) | `smbnt` | `users.lst` (14) × `passwords_smb.lst` (18) | *Password spraying* (uma senha por rodada) | 2 | `smbclient` “login successful” | `msfadmin`, `user` — `ADMIN$ - Access Allowed` |
| Web (DVWA) | `web-form` | `users_web.lst` (25) × `passwords_web.lst` (1.723) | Força bruta no formulário | 1 | Área restrita DVWA | `admin/password` |

**Total:** 7 linhas de sucesso, 5 pares usuário/senha únicos (porque `msfadmin/msfadmin` e `user/user` aparecem em FTP e SMB). Todos os acertos foram validados por um segundo meio; não houve falso positivo não confirmado.

> A matriz de achados com severidade (F-01 a F-06) está no [README.md](../../README.md), seção 9.6.

---

## 2. Anexos detalhados

- [_ftp_attack.md](_ftp_attack.md) — conceito FTP, enumeração (`nmap -sV`), wordlists, comando Medusa, resultados, validação com cliente `ftp`, análise e mitigação.
- [_smb_attack.md](_smb_attack.md) — conceito SMB/Samba/NTLM, `enum4linux`, política de senha, *password spraying*, laço `while read`, resultado, validação com `smbclient`, análise e mitigação.
- [_web_attack.md](_web_attack.md) — conceito HTTP/formulário/sessão, reconhecimento do DVWA, módulo `web-form`, `FORM-DATA`, tentativas com Hydra e erros 301/381, resultado `admin/password`, validação na área restrita, análise e mitigação.

---

## 3. Cronologia das evidências

Horário exibido nos logs/capturas: `-0500`. Os caminhos abaixo são relativos à raiz do repositório.

| Data/hora | Evento | Evidência |
|---|---|---|
| 01/12/2026 12:06–12:12 | `nmap -sn` e varredura inicial; 3 hosts | `report/1.scan/searching.txt`, `report/1.scan/screenshots/2026-12-01_12-07.png` |
| 01/12/2026 12:18–12:33 | Varredura de serviços e versões; varredura dirigida 21/22/80/139/445 | `report/2.enum/enum-01.txt` a `report/2.enum/enum-03.txt` |
| 01/12/2026 12:39–12:52 | `enum4linux`, limpeza de usuários, criação de wordlists | `report/2.enum/enum-04.txt`, `report/3.wordlists/screenshots/*` |
| 01/12/2026 15:07–17:39 | Ataque FTP; 4 acertos | `report/4.attack/ftp/ftp-result.txt`, `report/4.attack/ftp/screenshots/*` |
| 01/12/2026 19:05–19:42 | Reconhecimento do DVWA; tentativa comparativa com Hydra em `/dvwa/login.php` | `report/4.attack/web/screenshots/2026-12-01_19-*.png` |
| 02/12/2026 10:39–10:51 | Ataque Medusa no formulário; acerto `admin/password`; validação | `report/4.attack/web/web-app-result.txt`, `report/4.attack/web/screenshots/2026-12-02_10-*.png` |
| 02/12/2026 12:19–12:29 | *Spraying* SMB; 2 acertos | `report/4.attack/smb/smb-result.txt`, `report/4.attack/smb/screenshots/2026-12-02_12-19.png` |

> **Nota:** os logs consolides podem incluir mais de uma execução. As datas/horas acima são as marcas registradas nas evidências, não uma garantia de que cada linha corresponde a uma única execução.

---

## 4. Comandos (resumo)

**FTP**

```bash
medusa -h 192.168.122.201 -U users.lst -P passwords.lst \
  -M ftp -t 6 -v 4
```

**SMB (*spraying*)**

```bash
while read password; do
  medusa -h 192.168.122.201 -U users.lst -p "$password" \
    -M smbnt -t 2 -v 4 -b
done < passwords_smb.lst
```

**Web**

```bash
medusa -h 192.168.122.201 \
  -U users_web.lst -P passwords_web.lst \
  -M web-form \
  -m FORM:"/dvwa/vulnerabilities/brute/" \
  -m FORM-DATA:"get?username=&password=&Login=Login" \
  -m DENY-SIGNAL:"Username and/or password incorrect." \
  -m CUSTOM-HEADER:"Cookie: PHPSESSID=...; security=low" \
  -t 6 -v 4
```

**Validação**

```bash
ftp 192.168.122.201                       # FTP
smbclient //192.168.122.201/ADMIN$ -U "WORKGROUP\user"   # SMB
# Acessar /dvwa/ com admin/password no navegador        # Web
```

---

## 5. Evidências por serviço

Nesta seção, os caminhos são relativos a `report/4.attack/` (por exemplo, `ftp/ftp-result.txt` = `report/4.attack/ftp/ftp-result.txt`).

### FTP

- `ftp/ftp-result.txt` — 4 acertos.
- `ftp/screenshots/2026-12-01_15-44.png` — comando e início.
- `ftp/screenshots/2026-12-01_17-20.png` — acertos acumulados.
- `ftp/screenshots/2026-12-01_17-47.png` — resultado e validação `ftp`.
- `ftp/screenshots/Screenshot_2026-12-01_17_41_46.png` — captura adicional.
- `ftp/screencasts/screencast-attack-ftp.gif` — screencast.

### SMB

- `smb/smb-result.txt` — 2 acertos.
- `smb/screenshots/2026-12-02_12-19.png` — laço e parâmetros.
- `smb/screencasts/screencast-attack-smb.gif` — screencast.
- `../2.enum/enum-04.txt` — enumeração de usuários/shares/política.
- `../2.enum/enum-02.txt` — detecção de serviços e `message_signing disabled`.

### Web

- `web/web-app-result.txt` — 1 acerto (`admin/password`).
- `web/screenshots/2026-12-02_09-41.png` … `10-51.png` — reconhecimento, módulos, erros, acerto e validação.
- `web/screencasts/screencast-attack-web-1.gif`, `-2.gif`, `-3.gif` — screencasts.
- `2026-12-01_19-39.png` — tentativa comparativa com Hydra.

---

## 6. Leitura crítica das evidências

1. **IP:** algumas capturas mostram `192.168.122.281`; os logs e o alvo efetivo são `192.168.122.201`. Adote `.201`.
2. **Extensões:** capturas mostram `users.1st`/`passwords.1st`; os arquivos são `.lst` (semelhança tipográfica).
3. **Cookies:** os valores de `PHPSESSID` mudam e são segredos de sessão. Em relatório distribuído, mascare.
4. **Resultados consolidados:** `*-result.txt` pode conter acertos de execuções diferentes; use os timestamps para reconstruir a sequência.
5. **Validação:** todos os acertos foram confirmados por login/acesso independente. Se um futuro teste não tiver validação, trate o “ACCOUNT FOUND” como hipótese, não como achado confirmado.
6. **Escopo:** não houve exploração de vulnerabilidades de serviço, escalada ou exfiltração. O achado é credencial/autenticação/configuração.

---

## 7. Próximos passos sugeridos

- **Reteste após mitigação:** repetir com as mesmas listas, 1 thread e janela curta; confirmar que MFA/rate limiting/bloqueio impedem os acertos.
- **Testar outros serviços fora do escopo:** SSH, Telnet, MySQL, PostgreSQL, VNC, Tomcat — sempre com autorização e em laboratório.
- **Medir detecção:** registrar tentativas em logs/SIEM e verificar se os padrões (muitas falhas por conta; *spraying* muitos usuários/uma senha) geram alertas.
- **Documentar evidências de forma reprodutível:** comandos, listas, hashes de arquivos, timestamps e validação; evitar anexar cookies/senhas em versões distribuídas.
- **Atualizar o relatório:** incluir resultado do reteste, responsável e data; transformar recomendação em controle verificado.

---

## 8. Conclusão da pasta

Os três ataques confirmam o mesmo padrão: **credenciais previsíveis + ausência de bloqueio + serviço exposto = acesso**. A diferença está na estratégia — busca por conta em FTP/web e *spraying* em SMB — e no tipo de validação. O material é um bom exemplo de como documentar um teste de força bruta: comando, listas, resultado, validação, análise e mitigação. O próximo passo natural é transformar as recomendações em controles e repetir o teste para comprovar a eficácia.
