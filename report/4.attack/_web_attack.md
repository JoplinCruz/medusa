# Ataque ao formulário web com Medusa — anexo técnico

**Alvo:** 192.168.122.201 (Metasploitable 2)  
**Aplicação:** DVWA (Damn Vulnerable Web Application) — `/dvwa/vulnerabilities/brute/`  
**Serviço:** HTTP / TCP 80 — Apache httpd 2.2.8  
**Atacante:** Kali Linux — 192.168.122.215  
**Ferramenta:** Medusa 2.3 (módulo `web-form`); Hydra 9.7 em tentativa comparativa  
**Data das evidências:** 01/12/2026 e 02/12/2026 (horário -0500)  
**Escopo:** teste autorizado em laboratório isolado; credenciais fictícias.

---

## 1. Objetivo

Demonstrar a força bruta de um formulário de login web, a partir do reconhecimento do comportamento do formulário (método, campos, sinal de falha e cookies), até a validação de credenciais válidas na área restrita.

O alvo é o DVWA, um aplicativo deliberadamente vulnerável, configurado no nível `low`. Portanto, o achado é **didático**: o formulário não tem bloqueio/rate limiting e usa credenciais fracas. O objetivo não é demonstrar uma falha nova do DVWA, mas mostrar como a Medusa interage com um formulário HTTP e como reconhecer/corrigir os elementos necessários para uma brute force bem-sucedida.

---

## 2. Reconhecimento do formulário

O material inclui capturas do navegador e do DevTools. Pontos relevantes:

- URL: `http://192.168.122.201/dvwa/vulnerabilities/brute/`
- Página de vulnerabilidades do DVWA, seção “Brute Force”.
- Campos do formulário: `username`, `password` e `Login`.
- Método usado no teste: `GET` (o DVWA aceita; muitos aplicativos usam `POST`).
- Mensagem de falha: `Username and/or password incorrect.`
- Cookie de sessão: `PHPSESSID=...` e nível `security=low`.
- Área restrita: `Welcome to the password protected area admin` após login válido.

A análise do DevTools também mostrou uma requisição manual com `username=john&password=doe&Login=Login`, retornando a mensagem de falha. Isso confirma os nomes dos campos e o sinal de resposta antes de automatizar.

> **Por que GET?** O Medusa suporta `GET` e `POST` em `FORM-DATA`. O DVWA, no nível low, responde ao teste com `GET`; em um aplicativo real, o login costuma ser `POST`, e a configuração do módulo precisa espelhar o método/corpo exatos. O teste usa o que o alvo expõe, não o que é “melhor” em teoria.

---

## 3. Comando executado

O material original mostra placeholders `user.txt`/`pass.txt`; as listas reais são `users_web.lst` (25 contas) e `passwords_web.lst` (1.723 senhas). O comando corrigido/reproduzível:

```bash
medusa -h 192.168.122.201 \
  -U wordlists/users_web.lst \
  -P wordlists/passwords_web.lst \
  -M web-form \
  -m FORM:"/dvwa/vulnerabilities/brute/" \
  -m FORM-DATA:"get?username=&password=&Login=Login" \
  -m DENY-SIGNAL:"Username and/or password incorrect." \
  -m CUSTOM-HEADER:"Cookie: PHPSESSID=...; security=low" \
  -t 6 \
  -v 4
```

| Parâmetro | Significado |
|---|---|
| `-U users_web.lst` | 25 usuários |
| `-P passwords_web.lst` | 1.723 senhas |
| `-M web-form` | Módulo de formulário web |
| `-m FORM:"..."` | Caminho do formulário |
| `-m FORM-DATA:"get?..."` | Método GET e campos; o Medusa preenche `username=` e `password=` com os candidatos |
| `-m DENY-SIGNAL:"..."` | Texto de falha; se presente, a tentativa é negativa |
| `-m CUSTOM-HEADER:"Cookie: ..."` | Cookie de sessão e nível `security=low` |
| `-t 6` | 6 testes concorrentes |
| `-v 4` | Acertos apenas |

**Como o `FORM-DATA` funciona:** a sintaxe é `<MÉTODO>?<campo1>=<valor1>&<campo2>=<valor2>...`. O Medusa divide por `&`, usa o primeiro campo como “usuário” e o segundo como “senha”, e substitui o valor depois do `=` pelo candidato. Por isso, `get?username=&password=&Login=Login` é válido: os campos `username=` e `password=` estão vazios na template e são preenchidos pelo usuário/senha testados; `Login=Login` é fixo. O módulo não exige o placeholder `%U`/`%P` (isso é do módulo `wrapper`).

**Espaço de busca:** 25 × 1.723 = 43.075 pares. O log registra um acerto em `2026-12-02 10:41:10`.

---

## 4. Tentativas iniciais e correções

O material registra duas frentes:

1. **Hydra comparativo.** Uma tentativa com Hydra e `http-post-form` contra `/dvwa/login.php`, com o sinal `Login failed`, foi executada em 01/12. A captura mostra a mensagem “ataque bem sucedido”, mas não expõe o par credenciado. A credencial confirmada depois, no Medusa e no acesso à área restrita, foi `admin`/`password`. Isso mostra que a vulnerabilidade não é exclusiva da Medusa e que o sinal de resposta precisa estar correto.

2. **Medusa e erros 301/381.** A primeira execução do Medusa no formulário gerou erros como “error code 301” e “error code 381”, indicando que a resposta/requisição não foi aceita como esperado (redirecionamento, caminho, cookie ou nível de segurança). O ajuste incluiu:
   - o caminho exato `/dvwa/vulnerabilities/brute/`;
   - o nível `security=low` (minúsculas, coerente com o cookie);
   - um novo `PHPSESSID` copiado do navegador;
   - a confirmação do sinal de negativa;
   - a combinação de parâmetros do módulo.

> **Sobre o cookie:** `PHPSESSID` é um segredo de sessão. Em relatórios reais, mascare o valor. Aqui ele é mantido por ser evidência do teste, mas não deve ser reutilizado fora do laboratório. Fixar um cookie pode funcionar apenas se o aplicativo não renovar a sessão a cada tentativa; é uma limitação do cenário DVWA low. Em um app real com renovação de sessão, seria preciso automatizar o processamento de cookies/requisições (ou usar um módulo/ferramenta que suporte esse fluxo).

---

## 5. Resultado

Arquivo: `report/4.attack/web/web-app-result.txt`

```text
Medusa v2.3 [http://www.foofus.net] (C) JoMo-Kun / Foofus Networks <jmk@foofus.net>

2026-12-02 10:41:10 ACCOUNT FOUND: [web-form] Host: 192.168.122.201 User: admin Password: password [SUCCESS]
```

**Credencial válida:** `admin` / `password`.

Um acerto. A combinação está nas listas: `admin` é um usuário comum e `password` é uma das senhas mais previsíveis do mundo. No nível `low`, não há bloqueio/rate limiting, então o Medusa pode testar o par sem interrupção.

---

## 6. Validação

O material mostra o acesso à área restrita:

```text
Vulnerability: Brute Force
Login
Username:
Password:
(Login)

Welcome to the password protected area admin
```

A mensagem “Welcome to the password protected area admin” confirma que o usuário `admin` autenticou e acessou a área protegida. A validação é independente do Medusa: é a própria aplicação exibindo a mensagem de sucesso. O teste parou na comprovação do acesso; não houve exploração adicional (SQLi, command execution, etc.) por estar fora do escopo.

---

## 7. Interpretação

1. **Credenciais padrão/fracas.** `admin`/`password` é o exemplo clássico de conta administrativa com senha fraca. A combinação é previsível e estava nas listas.
2. **Ausência de proteção contra tentativas.** No nível `low`, não há bloqueio/rate limiting; 6 threads permitem testar rapidamente. Em um app real, rate limiting, *lockout* com *backoff*, CAPTCHA e MFA são controles diretos.
3. **Sinal de falha genérico.** A mensagem “Username and/or password incorrect.” não revela se o usuário existe, o que é bom. O problema não é a mensagem; é a ausência de limites e a senha fraca.
4. **Dependência de cookie/nível.** O teste usou `security=low` e um cookie fixo. Isso simplificou a automatização. Em produção, a renovação de sessão, CSRF, cookies e lógica de segurança podem exigir um fluxo mais complexo; isso limita a generalização do ataque, mas não invalida a vulnerabilidade de credenciais.
5. **DVWA é didático.** O achado não é que o DVWA seja “vulnerável a zero-day”; é que ele foi projetado para ser vulnerável. A lição para aplicações reais é não expor contas/senhas padrão, manter atualizações e aplicar controles de autenticação.
6. **Impacto.** Acesso à área restrita como `admin`. O impacto depende do que essa área expõe. Em um painel administrativo real, pode incluir dados, configurações e funcionalidades sensíveis; no DVWA, é um sandbox.

---

## 8. Mitigação recomendada

- **Não expor DVWA em produção.** Em desenvolvimento, isolar em rede/VPN e proteger com autenticação forte.
- **Rate limiting e bloqueio de conta** com *backoff* exponencial; cuidado para não criar DoS contra usuários legítimos; combinar com monitoramento de *spraying* (muitos usuários, poucas tentativas por conta).
- **MFA**, especialmente para contas administrativas; remover contas/senhas padrão; exigir senhas longas/únicas.
- **Cookies seguros:** `Secure`, `HttpOnly`, `SameSite`; HTTPS; renovação de sessão no login; proteção contra *session fixation*.
- **CSRF tokens** em formulários que alteram estado; eles dificultam automações, mas não substituem rate limiting/MFA. O material original diz que tokens anti-CSRF “invalidam” ferramentas tradicionais; isso é exagero: eles elevam a barreira e exigem que a ferramenta obtenha/parseie tokens, mas não são suficientes sozinhos.
- **Atualizações/configuração:** framework e dependências atualizadas; remover diretórios/arquivos desnecessários; configurar cabeçalhos de segurança; validar entrada.
- **Monitoramento/alertas:** tentativas de login por IP/usuário/global; padrões de *spraying*; sucesso incomum; registros sem expor senhas/cookies.
- **WAF/rate limiting em borda** como defesa complementar, não substituta de autenticação robusta.
- **Reteste** após as correções, com as mesmas listas em ambiente controlado, para confirmar que o acerto desaparece.

---

## 9. Evidência e reprodução

**Arquivos:**

- `report/4.attack/web/web-app-result.txt` — acerto `admin/password`.
- `report/4.attack/web/screenshots/2026-12-02_09-41.png` — página de vulnerabilidade/brute.
- `report/4.attack/web/screenshots/2026-12-02_09-53.png` — formulário DVWA.
- `report/4.attack/web/screenshots/2026-12-02_09-55.png` — requisição manual/GET e resposta de falha.
- `report/4.attack/web/screenshots/2026-12-02_09-59.png` — listagem de wordlists e comando.
- `report/4.attack/web/screenshots/2026-12-02_10-01.png` / `10-03.png` — módulos Medusa e ajuda do `web-form`.
- `report/4.attack/web/screenshots/2026-12-02_10-05.png` — primeira execução/erros 301/381 e comando ajustado.
- `report/4.attack/web/screenshots/2026-12-02_10-31.png` / `10-34.png` — `medusa -d` e ajuda do `web-form`.
- `report/4.attack/web/screenshots/2026-12-02_10-39.png` — comando final.
- `report/4.attack/web/screenshots/2026-12-02_10-43.png` / `10-49.png` — acerto `admin/password`.
- `report/4.attack/web/screenshots/2026-12-02_10-51.png` — área restrita “Welcome to the password protected area admin”.
- `report/4.attack/web/screencasts/screencast-attack-web-1.gif`, `-2.gif`, `-3.gif` — screencasts.
- `report/4.attack/web/screenshots/2026-12-01_19-39.png` — tentativa comparativa com Hydra.

**Reprodução (laboratório autorizado):**

```bash
# 1) garantir as listas
ls -l wordlists/users_web.lst wordlists/passwords_web.lst

# 2) executar
medusa -h 192.168.122.201 \
  -U wordlists/users_web.lst \
  -P wordlists/passwords_web.lst \
  -M web-form \
  -m FORM:"/dvwa/vulnerabilities/brute/" \
  -m FORM-DATA:"get?username=&password=&Login=Login" \
  -m DENY-SIGNAL:"Username and/or password incorrect." \
  -m CUSTOM-HEADER:"Cookie: PHPSESSID=...; security=low" \
  -t 6 -v 4

# 3) validar acessando /dvwa/ com admin/password
```

**Observações de fidelidade:**

- O material original usa placeholders `user.txt`/`pass.txt`; as listas reais são `users_web.lst`/`passwords_web.lst`.
- O cookie no material original (`4333c0f42524df731ac9f2c096da89c3`) é diferente do valor nas capturas (`2ba024b27f4403c1e9d8666b1d014128`); cookies de sessão mudam. O comando do relatório usa `...` para não fixar um valor desatualizado.
- As capturas às vezes mostram `192.168.122.281`; os logs e o alvo efetivo são `192.168.122.201`.
- O material original mostra `users.1st`/`passwords.1st`; os arquivos são `.lst`.
- O Hydra comparativo foi contra `/dvwa/login.php` com sinal `Login failed`; o Medusa usou `/dvwa/vulnerabilities/brute/` com sinal `Username and/or password incorrect.`. São endpoints/mensagens diferentes; não confundir os sinais.

---

## 10. Conclusão do anexo

O alvo web demonstrou o ciclo completo do brute force em aplicação: identificar o formulário, mapear campos/sinal/cookie, configurar o módulo `web-form`, corrigir erros de requisição e validar o acerto na área restrita. A credencial `admin`/`password` é fraca e previsível; a ausência de bloqueio no nível `low` permitiu o teste. A lição de defesa: **senhas padrão/fracas e ausência de rate limiting são falhas de configuração críticas**, especialmente em contas administrativas. MFA, remoção de contas padrão, rate limiting/lockout, cookies seguros, CSRF tokens (complementar) e monitoramento são as controles prioritários. O DVWA é um ambiente didático; em produção, o mesmo padrão exigiria resposta a incidente, análise de logs e correção imediata.
