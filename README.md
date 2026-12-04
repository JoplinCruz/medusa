![](images/ataque-da-medusa.gif)

# · MEDUSA ·

### O ataque da deusa

**Relatório técnico — teste de penetração autorizado em ambiente de laboratório**

| Campo | Valor |
|---|---|
| Objeto | Metasploitable 2 — `192.168.122.201` |
| Atacante | Kali Linux — `192.168.122.215` |
| Ferramenta principal | Medusa 2.3 |
| Ferramentas de apoio | Nmap 7.991, enum4linux 0.9.1, Hydra 9.7 (teste comparativo), cliente FTP, navegador com DevTools |
| Período das evidências | 01 a 02/12/2026 (horário exibido nos logs: `-0500`) |
| Elaboração | 03/12/2026 |
| Classificação | Uso interno/laboratório — contém credenciais fictícias de teste |
| Versão | 2.0 — relatório completo |

> **Aviso de segurança e ética:** este documento descreve ataques autorizados em um ambiente isolado, com uma imagem propositalmente vulnerável. As credenciais exibidas são fictícias e fazem parte do Metasploitable 2. Não execute estes comandos em sistemas sem autorização escrita. O objetivo é compreender o vetor de ataque para reforçar a defesa, não obter acesso indevido.

---

## Resumo executivo

**Objetivo:** demonstrar, em laboratório autorizado, a recuperação de credenciais em FTP, SMB e um formulário web DVWA com a Medusa 2.3.

**Alvo:** Metasploitable 2 em `192.168.122.201`; atacante Kali Linux em `192.168.122.215`.

**Resultado:** 7 linhas de sucesso em 3 serviços (FTP 4, SMB 2, web 1), correspondendo a 5 pares usuário/senha únicos. Todos foram validados por um segundo meio (login FTP, `smbclient` e área restrita). Os acertos foram `msfadmin/msfadmin`, `user/user`, `service/service`, `ftp/10foot` e `admin/password`.

**Achados:** 6 categorias (F-01 a F-06): 4 Alta e 2 Média, 0 Crítica. F-04 é transversal e não é um acerto adicional. A matriz completa está em 9.6.

**Causa raiz:** credenciais previsíveis (senha = usuário, `password`), ausência de bloqueio/rate limiting e serviços expostos/desnecessários. O SMB também apresentava assinatura desabilitada e política de senha fraca.

**Conclusão:** a força bruta foi viável porque a combinação de credencial fraca + ausência de controle + exposição se sustentou. A defesa prioriza MFA, rate limiting/bloqueio com *backoff*, remoção de credenciais padrão, desativação de serviços desnecessários, SMB signing/patch e monitoramento. O relatório é didático e não representa uma avaliação de organização real.

> **Publicação no GitHub:** mantenha este `README.md` na raiz do repositório, junto das pastas `images/` e `report/`. Os caminhos relativos das imagens e evidências dependem dessa estrutura. Se publicar apenas este arquivo isolado, os links e imagens não resolverão. O `.gitignore` exclui fontes `.webm` brutas não referenciadas; as versões `.gif` são as publicadas.

---

## Sumário

1. [Contexto e objetivos](#1-contexto-e-objetivos)
2. [Escopo, autorização e modelo de teste](#2-escopo-autorização-e-modelo-de-teste)
3. [Topologia e ambiente](#3-topologia-e-ambiente)
4. [Conceitos técnicos](#4-conceitos-técnicos)
5. [Metodologia](#5-metodologia)
6. [Fase 1 — Reconhecimento e varredura](#6-fase-1--reconhecimento-e-varredura)
7. [Fase 2 — Enumeração](#7-fase-2--enumeração)
8. [Fase 3 — Wordlists](#8-fase-3--wordlists)
9. [Fase 4 — Ataques de força bruta](#9-fase-4--ataques-de-força-bruta)
10. [Resultados consolidados](#10-resultados-consolidados)
11. [Análise de riscos e discussão](#11-análise-de-riscos-e-discussão)
12. [Mitigações e recomendações](#12-mitigações-e-recomendações)
13. [Conclusão](#13-conclusão)
14. [Apêndices](#14-apêndices)

---

## 1. Contexto e objetivos

O cenário é um teste de penetração didático contra os serviços de autenticação **FTP**, **SMB** e do **formulário de login de uma aplicação web**, utilizando a ferramenta **Medusa** no Kali Linux. O laboratório foi montado para demonstrar, de ponta a ponta, como o reconhecimento de rede, a enumeração de usuários e serviços, a construção de wordlists e o ataque paralelo de credenciais podem resultar em acesso não autorizado — e, mais importante, como essas mesmas decisões de engenharia informam as mitigações.

A Medusa é uma ferramenta de auditoria de login paralela e modular. Ela **não é um exploit**: ela não explora necessariamente uma falha de software. O que ela faz é testar pares de usuário/senha contra um serviço que aceita autenticação remota. O sucesso depende de três fatores: credenciais fracas ou reutilizadas, ausência de limites de tentativas e exposição desnecessária do serviço. Essa distinção é central para ler os resultados deste relatório: o problema encontrado é de **autenticação e configuração**, não um “zero-day” ou uma falha complexa.

### Objetivo geral

Demonstrar, em ambiente controlado e com evidência registrável, o ciclo completo de um ataque de força bruta online:

1. descobrir hosts e serviços expostos;
2. enumerar usuários, grupos e políticas de senha;
3. construir e limpar wordlists coerentes com o alvo;
4. executar ataques paralelos contra FTP, SMB e um formulário web;
5. validar cada credencial encontrada;
6. explicar o impacto e propor controles de mitigação.

### Objetivos específicos

- Identificar a topologia e os serviços abertos do alvo.
- Extrair nomes de usuários e informação de política de senha do SMB.
- Comparar a abordagem de força bruta clássica (muitas senhas por usuário) com a de *password spraying* (uma senha contra muitos usuários).
- Demonstrar a execução do Medusa com módulos `ftp`, `smbnt` e `web-form`.
- Validar os resultados por login interativo, evitando falsos positivos.
- Produzir um relatório técnico reproduzível, com comandos, evidências e recomendações.

### Pergunta de pesquisa

> Em um ambiente mal configurado, com credenciais fracas e sem controles de bloqueio, quão eficaz é uma ferramenta de força bruta paralela em revelar credenciais válidas em serviços comuns — e quais controles reduzem esse risco de forma proporcional ao esforço?

A resposta prática que o laboratório sustenta é: **a força bruta é viável sempre que a combinação de credencial fraca, ausência de *rate limiting* e exposição do serviço se sustenta**. A defesa mais eficaz não é esconder portas, mas tornar cada tentativa cara, ruidosa e inútil: MFA, senhas longas e únicas, bloqueio com *backoff*, segmentação, correção de configuração e monitoramento.

---

## 2. Escopo, autorização e modelo de teste

### 2.1 Escopo

**Dentro do escopo:**

- Descoberta de hosts no segmento `192.168.122.0/24`.
- Varredura de portas e detecção de versões em `192.168.122.201`.
- Enumeração de usuários, grupos, shares e políticas de senha via `enum4linux`.
- Testes de credenciais em:
  - FTP na porta 21;
  - SMB nas portas 139 e 445;
  - formulário de login do DVWA em `/dvwa/vulnerabilities/brute/`.
- Validação interativa das credenciais encontradas.
- Documentação de evidências e recomendações de mitigação.

**Fora do escopo:**

- Exploração de vulnerabilidades de serviço além da autenticação (por exemplo, *backdoor* do vsftpd, *bindshell* na porta 1524, vulnerabilidades do Samba, MySQL, PostgreSQL ou Tomcat).
- Movimento lateral, escalada de privilégios, perseguição a dados, *ransomware*, negativa de serviço ou qualquer ação destrutiva.
- Testes em sistemas reais, produção ou de terceiros.
- Uso de dados pessoais reais; as credenciais são do laboratório.

### 2.2 Autorização e ética

O teste foi realizado por uma única máquina virtual (Kali Linux) contra uma única máquina alvo (Metasploitable 2) em uma rede virtual isolada. Não houve acesso a sistemas externos, exfiltração de dados ou ações que alterassem o estado do alvo além dos logs de autenticação. As credenciais obtidas são contas do laboratório e não devem ser reutilizadas.

Em qualquer teste real, o primeiro passo é um **autorização por escrito** com escopo, janelas de teste, contatos de emergência e limites de impacto. O relatório deve ser tratado como informação sensível: nomes de usuário, senhas e headers de sessão são dados confidenciais. Neste documento, eles são mantidos apenas porque fazem parte da evidência do laboratório; em um relatório formal, recomenda-se mascarar os segredos ou armazená-los em cofre de credenciais com acesso restrito.

### 2.3 Modelo de teste

O teste é classificado como **caixa-preta (*black-box*) quanto às credenciais e à aplicação**, com reconhecimento ativo permitido — como em um teste externo. O conhecimento prévio de que o alvo é a imagem Metasploitable 2 é uma característica do cenário didático; em um ataque real, esse conhecimento não estaria disponível ao atacante. Por isso, os resultados não devem ser lidos como uma estimativa de resistência a um atacante que já conheça o ambiente. Eles demonstram **viabilidade e causas**, não uma vazão de risco quantificada.

---

## 3. Topologia e ambiente

### 3.1 Sistemas

| Host | IP | Papel | Sistema operacional / observação |
|---|---|---|---|
| `bazzite.local` | `192.168.122.1` | Host do ambiente virtual / hipervisor | NIC virtual QEMU, endereço MAC `00:00:00:00:00:00` |
| Metasploitable 2 | `192.168.122.201` | Alvo | Ubuntu 8.04 base, serviços deliberadamente vulneráveis |
| Kali Linux | `192.168.122.215` | Atacante | Distribuição Linux para testes de segurança, com Medusa, Nmap e ferramentas de RF |
| `bazzite.local` | — | Host do ambiente | Aparece na varredura como terceiro host ativo; não é o alvo |

O segmento é `192.168.122.0/24`. A varredura inicial encontrou **3 hosts ativos** em 256 endereços: `192.168.122.1`, `192.168.122.201` e `192.168.122.215`. O endereço `192.168.122.201` é o alvo; `192.168.122.215` é o Kali; `192.168.122.1` é o host do ambiente.

> **Nota de consistência:** algumas capturas do material original exibem `192.168.122.281`. Os logs de evidência (`searching.txt`, `enum-*.txt`, `*-result.txt`) e os comandos registrados usam `192.168.122.201`, que é o IP do alvo nesta topologia. Trata-se de inconsistência de captura/edição; este relatório adota `192.168.122.201`.

### 3.2 Diagrama simplificado

```text
                 Rede virtual 192.168.122.0/24
                          |
        +-----------------+------------------+
        |                                    |
[Host bazzite .1]                   [Alvo Metasploitable .201]
   hipervisor                            Ubuntu 8.04
        |                                    |
[Kali Linux .215] ---------------------> [FTP 21, SSH 22, HTTP 80,
 atacante                                 SMB 139/445, ...]
 Medusa, Nmap, enum4linux
```

### 3.3 Ferramentas e versões

- **Medusa 2.3** — auditoria paralela e modular de login.
- **Nmap 7.991** — descoberta de hosts, varredura de portas e detecção de serviços/versões.
- **enum4linux 0.9.1** — enumeração de SMB: usuários, grupos, shares, políticas e SIDs.
- **Hydra 9.7** — usada em uma tentativa comparativa contra o formulário web; não é a ferramenta principal do relatório.
- **Cliente FTP** (`ftp`) — validação interativa das credenciais.
- **Navegador + DevTools** — análise do formulário DVWA, parâmetros, cookies e respostas.
- **Wordlists** — `users.lst`, `users_web.lst`, `passwords.lst`, `passwords_web.lst` e `passwords_smb.lst`.

---

## 4. Conceitos técnicos

### 4.1 O que é um teste de penetração

Um teste de penetração é um processo estruturado para identificar, explorar e documentar vulnerabilidades dentro de um escopo autorizado. As fases comuns são: planejamento e definição de escopo; reconhecimento; varredura e enumeração; exploração; acesso pós-exploração; limpeza; e relatório. Neste laboratório, o foco para além da autenticação fica fora do escopo: o objetivo é demonstrar a **recuperação de credenciais**, não construir uma cadeia de exploração completa.

A distinção entre **força bruta online** e **quebra de senha offline** é importante:

- **Online:** o atacante envia tentativas de autenticação ao serviço (FTP, SMB, login web). O ritmo é limitado pela rede, pelo serviço e por controles de bloqueio. É o que a Medusa faz aqui.
- **Offline:** o atacante obtém um hash (ou um arquivo cifrado) e testa candidatos localmente, sem contatar o serviço. Ferramentas como John the Ripper e hashcat atuam nesse cenário, com muito mais throughput. A Medusa não substitui essa fase; ela é uma ferramenta de teste online.

O termo “crackear” usado em alguns materiais é coloquial. Neste relatório, “recuperar credenciais” significa obter um par válido por tentativa online; não se alterou o hash nem se descifrou um segredo offline.

### 4.2 Força bruta e variações

**Definição geral:** força bruta é o teste sistemático de credenciais até que uma combinação válida seja aceita. Ela não depende, necessariamente, de uma vulnerabilidade de software; depende de a autenticação ser fraca, sem limites e com credenciais previsíveis.

#### Ataque de dicionário

O atacante utiliza uma *wordlist* — normalmente um arquivo `.lst`, `.txt` ou similar — com nomes, senhas comuns, variações e combinações. A lista pode ser construída manualmente, derivada de vazamentos públicos, de regras de política da organização ou de observação do perfil dos usuários. A força do ataque depende da qualidade da lista e da força das senhas: uma senha comum ou baseada em nome/apelido cai rápido; uma senha longa, aleatória e única não cai, a menos que a lista seja grande o suficiente.

#### Ataque de força bruta pura (“permutação”)

Neste modelo, o atacante **gera** combinações a partir de um alfabeto e de um comprimento, em vez de consultar uma lista. O termo “permutação” é usado popularmente; tecnicamente, senhas são permutações **com repetição** de caracteres (a mesma letra pode aparecer mais de uma vez). O espaço de busca é:

A fórmula é **tentativas = N^L**.

Onde N é o tamanho do alfabeto e L o comprimento. Exemplos:

| Cenário | Alfabeto | Comprimento | Espaço aproximado |
|---|---|---:|---:|
| PIN numérico | 10 | 4 | 10.000 |
| PIN numérico | 10 | 6 | 1.000.000 |
| Alfanumérico (maiúsc./minúsc./números) | 62 | 6 | ~56,8 bilhões |
| Caracteres impressos ASCII (letras, números, símbolos) | 95 | 6 | ~735 bilhões |
| Caracteres impressos ASCII | 95 | 8 | ~6,6 quadrilhões |

O material original citava “cerca de 50 bilhões” para seis caracteres com maiúsculas, minúsculas, números e símbolos. Esse número corresponde mais ao alfabeto alfanumérico (62), não ao conjunto estendido (95). A correção matemática é importante porque mostra que **cada caractere adicional multiplica o espaço pelo tamanho do alfabeto**: passar de 6 para 7 caracteres com 95 símbolos multiplica o custo por 95. O tempo de ataque também depende da taxa de tentativas do serviço; em um serviço remoto, latência e bloqueios reduzem muito o que é possível em um dia.

#### Ataque híbrido

O ataque híbrido combina uma wordlist com regras de mutação: trocar `a` por `@`, `l` por `1`, acrescentar `123`, `2026`, capitalizar, duplicar caracteres etc. É a abordagem mais eficiente em muitos cenários reais, porque começa com palavras prováveis e aplica transformações que o usuário tende a fazer. O Medusa, em sua configuração padrão, não aplica regras complexas; ele testa as listas fornecidas. Ferramentas como hashcat (offline) e opções de regra em outros testes fazem esse papel com mais sofisticação. No laboratório, a “híbridez” vem da curadoria das listas: nomes de usuário, senhas comuns, variações e padrões do ambiente.

#### Password spraying

O *password spraying* usa **uma senha comum contra muitas contas**, em vez de muitas senhas contra uma conta. O objetivo é evitar o bloqueio por conta após um número limitado de falhas e explorar a hipótese de que várias pessoas usam a mesma senha de organização (por exemplo, uma senha de *onboarding* ou uma senha corporativa previsível). Ele exige uma lista de usuários válidos ou prováveis e geralmente é mais lento que a força bruta por conta; em troca, reduz a chance de disparar bloqueios individuais.

Vale corrigir uma imprecisão comum: o spraying não “impede que o IP seja bloqueado” apenas; ele também contorna políticas de bloqueio **por conta**. Se a política limitar por IP, o spraying ainda pode ser detectado e bloqueado. Defesas eficazes observam o padrão distribuído: muitas contas, poucas tentativas por conta, a mesma senha, um mesmo IP/intervalo.

#### Credential stuffing

O *credential stuffing* usa pares de usuário/senha **vazados** em breaches e os testa em outros serviços, aproveitando a reutilização de senhas. Não é uma tentativa de adivinhar uma senha nova; são credenciais que já existem. A taxa de sucesso costuma ser baixa por tentativa, mas o volume é enorme. Diferenciais: usa *combo lists* (e-mail/usuário + senha), costuma vir de vazamentos, e é detectado por padrões de automatização, repetibilidade e geolocalização inconsistente. A defesa inclui verificação contra listas de senhas vazadas, MFA e bloqueio de reutilização.

#### Comparação rápida

| Tipo | Entrada principal | Objetivo | Velocidade | Risco de bloqueio por conta | Detecção típica |
|---|---|---|---|---|---|
| Força bruta pura | Geração por alfabeto/comprimento | Testar todas as combinações | Média/alta, depende do espaço | Alto se concentrado em 1 conta | Muitas falhas no mesmo usuário |
| Dicionário | Wordlist | Testar senhas prováveis | Média/alta | Alto/médio | Padrão de falhas, volume |
| Híbrido | Wordlist + regras | Cobrir variações humanas | Média | Alto/médio | Padrão de falhas, variações |
| Password spraying | 1 senha × muitos usuários | Evitar bloqueio por conta | Baixa/média | Baixo por conta, mas alto por IP/fan-out | Muitos usuários, 1 senha, falhas distribuídas |
| Credential stuffing | Pares vazados | Explorar reutilização | Altíssima (volume) | Baixo/médio por conta | Padrões automatizados, dados de breach |

### 4.3 Protocolos, sessões e federação

O material original mistura **protocolos de autenticação** com **modelos de sessão/estado** e **federação**. Eles são camadas diferentes e vale separar:

**Protocolos/mecanismos de autenticação e autorização:**

- **OAuth 2.0 / OpenID Connect (OIDC):** autorização delegada e identidade via provedor; o OIDC adiciona uma camada de identidade sobre o OAuth 2.0.
- **SAML:** troca de asserções de identidade entre provedores de identidade e aplicações, comum em SSO corporativo.
- **Kerberos:** autenticação baseada em tokens e segredos compartilhados, comum em domínios Windows/Active Directory.
- **LDAP:** acesso a diretórios e consulta de atributos; pode usar bind simples (senha em texto, se não houver TLS) ou LDAPS.
- **RADIUS:** autenticação/autorização para acesso de rede (Wi-Fi, VPN, 802.1X).

Nenhum desses mecanismos é necessariamente “senha solta”; muitos usam senhas, certificados, tokens ou cookies. O laboratório foca em **autenticação local por usuário/senha** em FTP, SMB e um formulário web, não em SSO federado.

**Modelos de sessão/estado:**

- **Stateless (sem estado):** o servidor não guarda a sessão em memória/banco; ele valida um token emitido no login (por exemplo, JWT assinado). O cliente envia o token em cada requisição. Vantagens: escala e simplicidade; riscos: roubo de token, revogação mais difícil, necessidade de validar `iss`, `aud`, expiração e algoritmo. Um JWT não é “inviolável”; assinatura não criptografa o payload.
- **Stateful (com estado):** o servidor cria uma sessão e armazena o estado (usuário, atributos, expiração) em memória, banco ou cache; o cliente recebe um identificador de sessão (cookie). Vantagens: revogação fácil; riscos: precisa de estado compartilhado em escala, proteção contra *session fixation*, cookies `Secure`/`HttpOnly`/`SameSite`.
- **Federação:** a aplicação delega a autenticação a um provedor de identidade (IdP), como Google, Microsoft ou um SSO corporativo. O IdP autentica e emite um token/asserção (SAML, OIDC); a aplicação confia e libera acesso sem conhecer a senha. Vantagens: SSO, MFA centralizado; riscos: confiança no IdP, validação de asserções, *blast radius* do SSO, gestão de revogação.

Para o tema deste relatório, o ponto prático é: **força bruta ataca o fator “conhece algo” (senha)**. MFA, rate limiting e bloqueio atacam a viabilidade de testar muitas senhas; a arquitetura de sessão/federação afeta o impacto após o login e a possibilidade de revogação.

### 4.4 O serviço FTP

O FTP (File Transfer Protocol) é um protocolo cliente-servidor para transferência de arquivos, com conexões de controle e de dados. Historicamente, as credenciais (`USER`, `PASS`) trafegam **em texto claro**; por isso, em redes não confiáveis, o FTP é considerado inseguro. O vsftpd 2.3.4 encontrado no alvo é uma implementação leve e antiga, com autenticação local e, neste laboratório, login anônimo habilitado. O FTP pode operar em modo ativo ou passivo; a escolha afeta o firewall e a conexão de dados. O SFTP (sobre SSH) e o FTPS (FTP sobre TLS) são alternativas modernas, mas nem todas as implementações oferecem suporte equivalente; a decisão depende do ecossistema.

O FTP é relevante para este laboratório porque: (a) expõe uma tela de login simples; (b) permite credenciais claras na captura; (c) frequentemente usa contas de serviço com senhas fracas; e (d) o acesso anônimo pode ser tão grave quanto o brute force para determinados dados.

### 4.5 O serviço SMB

O SMB (Server Message Block) é um protocolo de compartilhamento de arquivos, impressoras e comunicação entre sistemas, originalmente associado à Microsoft e implementado no Linux/Unix pelo Samba. Ele opera principalmente sobre TCP 445 (SMB direto) e, em ambientes legados, sobre TCP 139 via NetBIOS. A autenticação pode usar NTLM (LM/NTLMv1/NTLMv2) ou Kerberos em domínios; o SMB também negocia assinatura de mensagem e níveis de segurança.

O SMB é um alvo clássico em pentests porque:

- expõe shares e credenciais;
- permite enumeração de usuários, grupos e políticas (por exemplo, com `enum4linux`);
- historicamente teve vulnerabilidades graves (por exemplo, MS17-010/EternalBlue em SMBv1);
- em ambientes mal configurados, shares administrativos e anônimos são acessíveis.

No alvo, o Samba 3.0.20 (Debian) responde nas portas 139/445. A enumeração mostrou o workgroup `WORKGROUP`, o computador `METASPLOITABLE`, 36 contas, shares `print$`, `tmp`, `opt`, `IPC$` e `ADMIN$`, e uma política de senha com mínimo de 5 caracteres, complexidade desabilitada e nenhum limite de bloqueio de conta. O share `tmp` foi mapeado/listável; `print$` e `opt` retornaram negação. Esses são os insumos para o teste de *password spraying*.

### 4.6 O serviço web e o formulário de login

Uma aplicação web autentica por requisições HTTP/HTTPS. Um formulário de login normalmente envia campos (`username`, `password`, `Login`) por GET ou POST; o servidor valida e, em caso de sucesso, devolve uma resposta de sucesso e/ou um cookie de sessão (`PHPSESSID` no DVWA). A resposta de falha pode incluir uma mensagem genérica (“Username and/or password incorrect.”), códigos de status, redirecionamentos ou diferenças de tempo. Ferramentas de força bruta precisam de:

- a URL/formulário exato;
- os nomes dos campos e o método;
- uma **sinal de negativa** (*deny signal*) para distinguir falha de sucesso;
- tratamento de cookies/sessão, se necessário;
- cuidado com redirecionamentos, *captchas*, limites e mensagens genéricas.

O DVWA (Damn Vulnerable Web Application) é um aplicativo deliberadamente vulnerável, usado para aprendizado. No nível `low`, as proteções são mínimas: não há bloqueio por tentativa, a validação é simples e o formulário de *brute force* está exposto. Isso torna o laboratório didático, mas não representa uma aplicação bem configurada. O teste com Medusa usa o módulo `web-form`, que permite informar o caminho do formulário, os campos, o sinal de negativa e headers personalizados (como o cookie de sessão).

> **Por que o teste usa um cookie fixo e `security=low`?** Porque o objetivo é reproduzir a variável de credencial, não estudar o ciclo completo de renovação de sessão. Em um aplicativo real, o cookie pode mudar a cada login, haver proteção CSRF, e a abordagem exigiria script próprio ou suporte a estado. Isso é uma limitação do laboratório, não uma recomendação de ataque.

### 4.7 Medusa: arquitetura e opções

A Medusa é um “parallel network login auditor”: núcleo em C, módulos `.mod` por serviço, testes concorrentes por threads. A entrada de alvos pode ser única ou em arquivo (`-h`/`-H`, `-u`/`-U`, `-p`/`-P`, `-C` para combinações `host:user:password`). O parâmetro `-t` define o número total de logins testados concorrentemente (com t × T threads possíveis, onde `T` é o número de hosts). A versão usada é 2.3; a documentação de referência descreve recursos como `-O` (log), `-e` (testar senha vazia e/ou usuário=senha), `-f`/`-F` (parar após o primeiro acerto, no host ou globalmente), `-Z` (retomada) e `-L` (uma credencial por thread).

Neste laboratório, os parâmetros relevantes são:

| Parâmetro | Função no laboratório |
|---|---|
| `-h <ip>` | Alvo único |
| `-U <arquivo>` | Lista de usuários |
| `-P <arquivo>` | Lista de senhas |
| `-M <módulo>` | `ftp`, `smbnt` ou `web-form` |
| `-m ...` | Opção do módulo (FORM, FORM-DATA, DENY-SIGNAL, CUSTOM-HEADER) |
| `-t <n>` | Testes concorrentes |
| `-v 4` | Nível de verbosidade 4: exibe mensagens de “ACCOUNT FOUND” (encontros), reduzindo o ruído |
| `-b` | Suprime o banner de inicialização da Medusa |

> **Precisão sobre `-v`:** o man page descreve níveis de 0 a 6; o nível 4 corresponde a “ACCOUNT FOUND”. O nível padrão é 5. Portanto, `-v 4` não é “debug máximo”; ele filtra a saída para acertos, o que é útil em relatórios. Para depurar uma execução, use níveis maiores (`-v 5`, `-v 6`) ou `-w` para debug de erros.

**Módulos utilizados:**

- `ftp`: testa credenciais FTP/FTPS.
- `smbnt`: testa SMB (SMBv1-3, assinatura, LM/NTLM/NTLMv2); também pode testar hashes NTLM em certos cenários.
- `web-form`: testa formulários HTTP GET/POST com campos e sinal de negativa configuráveis.

### 4.8 Wordlists: construção, limpeza e uso

Uma wordlist de usuários contém contas prováveis; uma wordlist de senhas contém candidatos de senha. O ataque padrão do Medusa cruza os dois (produto cartesiano), salvo quando se usa uma senha única (`-p`) ou um arquivo de combinações (`-C`). A qualidade da lista importa mais que a quantidade: 20 senhas prováveis costumam ser mais eficazes que 1 milhão de aleatórias.

No laboratório:

- `users.lst` — 14 contas extraídas/enriquecidas a partir do `enum4linux` (subconjunto das 36 contas, focado em contas humanas/serviço relevantes).
- `users_web.lst` — 25 contas, incluindo nomes típicos de aplicação web (`admin`, `manager`, `system`, `newuser`, etc.).
- `users_folder.lst` — 10.352 entradas com prefixo `~`, de uma wordlist de diretórios/home directories; é um ativo auxiliar de enumeração de pastas, não usado nos comandos de credenciais registrados.
- `passwords.lst` e `passwords_web.lst` — 1.723 senhas cada, com senhas comuns, variações e nomes de conta; a lista contém explicitamente `msfadmin`, `root`, `user`, `service` e `ftp`, o que explica os acertos “usuário=senha”.
- `passwords_smb.lst` — 18 senhas, pensadas para *spraying*: senhas comuns e nomes de conta (`123456`, `admin`, `ftp`, `list`, `msfadmin`, `mysql`, `password`, `postfix`, `root`, `service`, `sync`, `sys`, `syslog`, `tomcat55`, `user`, `welcome123`, `www-data`).

A limpeza de uma wordlist envolve remover linhas vazias, duplicatas, espaços, comentários e corrompidos; padronizar codificação; validar que não há campos incompletos; e documentar a origem. O script ilustrado no material (`clean_users.py`) lê a saída do `enum4linux`, filtra linhas que começam com `index:`, extrai a conta de `Account:`/`Name:` e grava `output_cleaned.txt`. É um exemplo de automação simples; em produção, valide o formato e use ferramentas/manter versões, pois mudanças no formato da saída quebram o parser.

### 4.9 Por que Medusa? Comparação rápida

A escolha da Medusa não é a única possível; ela foi usada porque o laboratório precisava de um ferramental modular com suporte a FTP, SMB e formulário web, com execução paralela e saída relatória. A comparação abaixo contextualiza as alternativas e corrige imprecisões comuns.

| Ferramenta | Papel principal | Observação técnica |
|---|---|---|
| **Medusa** | Auditoria paralela e modular de login (FTP, SMB, web-form, etc.) | Escolhida no laboratório; comandos simples, módulos por serviço, boa saída para relatórios. |
| **Hydra** | Força bruta online paralela, muitos protocolos | Alternativa comum; é baseada em CPU e paralelismo por processos/threads, **não** em GPU. Usada em tentativa comparativa no alvo web. |
| **Ncrack** | Autenticação em alta velocidade, foco em redes/hosts | Útil para ambientes grandes e gestão de tempos/hosts; não foi o foco aqui. |
| **John the Ripper** | Quebra de senha **offline** de hashes/arquivos | Outra fase do ataque; não substitui o teste online de credenciais. A versão jumbo amplia formatos e suporte a CPU/OpenCL. |
| **WPScan** | Auditoria/ataque de instalações WordPress | Específico de WordPress; o alvo web era DVWA, não WordPress. |
| **Patator** | Ferramenta muito personalizável, modular | Mais complexa de configurar; útil para protocolos/fluxos customizados. |

**Ponto conceitual comum:** nenhuma dessas ferramentas “exploda” o serviço por si só. Elas testam credenciais (ou hashes, no caso offline). A eficácia depende do alvo, das listas, da taxa de tentativas e dos controles presentes. Isso vale para Medusa, Hydra, Ncrack, John etc.

---

## 5. Metodologia

O teste segue um fluxo reproduzível, com evidência em cada etapa:

1. **Definição de escopo e autorização** — alvo, redes, serviços, janelas e limites.
2. **Descoberta de hosts** — `nmap -sn 192.168.122.0/24`.
3. **Varredura de portas e versões** — `nmap -sV` no alvo; varredura dirigida às portas relevantes.
4. **Enumeração** — `enum4linux -a`, análise de shares/política, inspeção do formulário web.
5. **Preparação de wordlists** — extração/limpeza de usuários; curadoria de senhas; validação.
6. **Ataque** — Medusa com módulos `ftp`, `smbnt` e `web-form`; parâmetros mínimos e registros.
7. **Validação** — login interativo (FTP, `smbclient`) e acesso à área restrita web.
8. **Evidência** — captures de tela, logs de saída, hashes/tempos, índice de arquivos.
9. **Análise** — separar acerto real de falso positivo; identificar causa raiz; avaliar impacto.
10. **Mitigação e reteste** — controles, priorização, plano de verificação.

**Critérios de validação:** um “ACCOUNT FOUND” só é aceito como achado se houver uma segunda evidência independente (login interativo ou acesso à área restrita). Isso evita falsos positivos causados por sinais de resposta mal configurados, redirecionamentos ou mensagens genéricas.

**Métricas registradas:** número de usuários, senhas, espaço de busca, número de acertos, serviço, módulo, threads, nível de verbosidade, timestamps e resultado da validação. O relatório não afirma *throughput* medido porque os logs consolidados não registram de forma confiável o número de tentativas por segundo em todas as execuções.

---

## 6. Fase 1 — Reconhecimento e varredura

### 6.1 Objetivo

Descobrir quais hosts do segmento estão ativos e isolar o alvo.

### 6.2 Comando e saída

```bash
nmap -sn 192.168.122.0/24
```

Saída registrada em `report/1.scan/searching.txt`:

```text
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-01 12:12 -0500
Nmap scan report for bazzite.local (192.168.122.1)
Host is up (0.00014s latency).
MAC Address: 00:00:00:00:00:00 (QEMU virtual NIC)
Nmap scan report for 192.168.122.201
Host is up (0.00076s latency).
MAC Address: 00:00:00:00:00:00 (QEMU virtual NIC)
Nmap scan report for kali (192.168.122.215)
Host is up.
Nmap done: 256 IP addresses (3 hosts up) scanned in 2.41 seconds
```

### 6.3 Interpretação

- `-sn` faz descoberta de hosts sem varredura de portas. Em rede local, o Nmap pode usar ARP, o que explica os endereços MAC; em faixas remotas, usaria ICMP/ARP/TCP conforme a topologia.
- Foram encontrados 3 hosts: o host do ambiente (`.1`), o alvo (`.201`) e o Kali (`.215`).
- O alvo responde e é alcançado; a latência é baixa, típica de rede virtual.
- O MAC `52:54:00:...` é de virtualização QEMU/KVM, o que confirma o ambiente virtualizado.

**Evidência:** `report/1.scan/searching.txt`; `report/1.scan/screenshots/2026-12-01_12-07.png`; `report/1.scan/screencasts/screencast-scan.gif`.

![Varredura de hosts — nmap -sn 192.168.122.0/24](report/1.scan/screenshots/2026-12-01_12-07.png)

---

## 7. Fase 2 — Enumeração

### 7.1 Varredura de portas e serviços

Com o alvo identificado, o próximo passo é descobrir portas abertas e versões de serviços. O comando registrado é uma varredura com detecção de versão:

```bash
nmap -sV 192.168.122.201
```

A saída `report/2.enum/enum-01.txt` mostra 23 portas abertas (entre as 1.000 portas da top default), com 977 fechadas. Os serviços mais relevantes:

| Porta | Serviço | Versão / identificação | Relevância para o laboratório |
|---|---|---|---|
| 21/tcp | ftp | vsftpd 2.3.4 | Alvo do ataque FTP; login anônimo habilitado |
| 22/tcp | ssh | OpenSSH 4.7p1 Debian 8ubuntu1 | Serviço remoto; fora do escopo, mas versão antiga |
| 23/tcp | telnet | Linux telnetd | Texto claro; fora do escopo |
| 25/tcp | smtp | Postfix smtpd | Correio; fora do escopo |
| 53/tcp | domain | ISC BIND 9.4.2 | DNS; fora do escopo |
| 80/tcp | http | Apache httpd 2.2.8 (Ubuntu) DAV/2 | DVWA e formulário de login |
| 111/tcp | rpcbind | RPC bind 2 | RPC/NFS; fora do escopo |
| 139/tcp | netbios-ssn | Samba smbd 3.X-4.X | SMB legado; alvo do ataque SMB |
| 445/tcp | microsoft-ds | Samba smbd 3.0.20-Debian | SMB moderno; alvo do ataque SMB |
| 512/tcp | exec | `exec?` | r-services; inseguro, fora do escopo |
| 513/tcp | login | `login` | rlogin; fora do escopo |
| 514/tcp | shell | `shell?` | rsh; fora do escopo |
| 1099/tcp | rmiregistry | GNU Classpath grmiregistry | RMI; fora do escopo |
| 1524/tcp | bindshell | Metasploitable root shell | Backdoor proposital; fora do escopo |
| 2049/tcp | nfs | NFS 2-4 | NFS; fora do escopo |
| 2121/tcp | ftp | ProFTPD 1.3.1 | Segundo FTP; fora do escopo |
| 3306/tcp | mysql | MySQL 5.0.51a-3ubuntu5 | Banco de dados; fora do escopo |
| 5432/tcp | postgresql | PostgreSQL 8.3.0-8.3.7 | Banco de dados; fora do escopo |
| 5900/tcp | vnc | VNC 3.3 | Acesso remoto gráfico; fora do escopo |
| 6000/tcp | X11 | X11 (access denied) | X11; fora do escopo |
| 6667/tcp | irc | UnrealIRCd | IRC; fora do escopo |
| 8009/tcp | ajp13 | Apache Jserv 1.3 | AJP; fora do escopo |
| 8180/tcp | http | Apache Tomcat/Coyote 1.1 | Aplicação Java; fora do escopo |

> **Leitura:** a presença de 23 portas abertas em uma VM de laboratório é esperada. Em um ambiente real, cada serviço exposto aumenta a superfície de ataque; a boa prática é expor apenas o necessário e segmentar. O fato de a VM ser deliberadamente vulnerável não valida a exposição em produção.

![Nmap com detecção de versões](report/2.enum/screenshots/2026-12-01_12-25.png)

![Varredura dirigida às portas 21/22/80/139/445](report/2.enum/screenshots/2026-12-01_12-33.png)

### 7.2 Varredura dirigida às portas do laboratório

A partir da identificação dos serviços, o teste foca nas portas dos alvos:

```bash
nmap -sV -p 21,22,80,139,445 192.168.122.201
```

A saída (`report/2.enum/enum-03.txt`) confirma, em cerca de 12 segundos:

- `21/tcp` — ftp — vsftpd 2.3.4
- `22/tcp` — ssh — OpenSSH 4.7p1 Debian 8ubuntu1
- `80/tcp` — http — Apache httpd 2.2.8 (Ubuntu) DAV/2
- `139/tcp` — netbios-ssn — Samba smbd 3.X-4.X
- `445/tcp` — netbios-ssn — Samba smbd 3.0.20-Debian

Essa varredura dirigida é mais rápida e reduz o ruído; ela também é um exemplo de como o reconhecimento inicial define o escopo do teste. A versão completa (`enum-02.txt`) adiciona detalhes de banners, `ftp-syst`, `ssh-hostkey`, `rpcinfo`, `smb-os-discovery`, `smb-security-mode`, entre outros.

**Achado relevante:** o `enum-02` mostra `smb-security-mode: message_signing: disabled (dangerous, but default)`. A ausência de assinatura de mensagem facilita manipulamentos/cegos na camada SMB e é uma falha de configuração, independente da força bruta.

### 7.3 Enumeração de usuários, shares e política de senha (SMB)

Com SMB acessível, o `enum4linux` é a ferramenta natural. O comando registrado:

```bash
sudo enum4linux -a 192.168.122.201 | tee output.txt
```

- `-a` executa todos os módulos de enumeração disponíveis.
- `tee` salva a saída no terminal e em `output.txt`, preservando evidência.

**Principais achados em `report/2.enum/enum-04.txt`:**

- Workgroup/domain: `WORKGROUP`; computador: `METASPLOITABLE`; OS: Samba 3.0.20-Debian.
- 36 contas listadas, incluindo `root`, `msfadmin`, `user`, `ftp`, `service`, `postgres`, `mysql`, `tomcat55`, `sys`, `bin`, `daemon`, etc.
- Shares: `print$` (denied), `tmp` (mapping OK, listing OK, writing N/A), `opt` (denied), `IPC$` e `ADMIN$` (N/A). O share `tmp` é acessível para listagem; isso é um risco adicional se contiver dados.
- Política de senha: mínimo de 5 caracteres; histórico nenhum; idade máxima não definida; complexidade desabilitada (`000000`); limite de bloqueio de conta: **none**; contagem de bloqueio reiniciada em 30 minutos; duração de conta bloqueada: 30 minutos. A política é fraca e não impede tentativas repetidas.
- RID cycling descobriu o SID `S-1-5-21-1042354039-2475377354-766472396` e listou contas/grupos (por exemplo, `Administrator`, `Domain Admins`, `Domain Users`, `root`, `daemon`).
- Nenhuma impressora foi retornada.

**Interpretação:** a enumeração fornece o insumo mais valioso para o brute force: nomes de usuário reais e uma política que não inviabiliza o teste. A ausência de limite de bloqueio é especialmente importante; sem ela, a Medusa pode testar muitas combinações sem que o alvo interrompa a conta. O share `tmp` acessível é um achado separado, que não foi explorado por escopo; merece destaque em um teste real (possível exposição de dados).

**Evidência:** `report/2.enum/enum-04.txt`; `report/3.wordlists/screenshots/2026-12-01_12-41.png`; `report/2.enum/screencasts/screencast-scan-users.gif`.

![enum4linux — usuários do SMB](report/3.wordlists/screenshots/2026-12-01_12-41.png)

### 7.4 Enumeração do serviço web (DVWA)

O alvo web é o DVWA, acessado em `http://192.168.122.201/dvwa/`. A página de vulnerabilidades lista “Brute Force”; o formulário está em `/dvwa/vulnerabilities/brute/`. A análise com DevTools mostrou:

- método e caminho usados no teste: `GET /dvwa/vulnerabilities/brute/` com os campos `username`, `password` e `Login`;
- campo de senha e de usuário; botão `Login`;
- mensagem de falha: “Username and/or password incorrect.”;
- cookie de sessão `PHPSESSID` e nível `security=low`;
- a área restrita exibe “Welcome to the password protected area” após login válido.

Esses elementos são o que o módulo `web-form` precisa: URL, campos, sinal de negativa e, se necessário, cookie. A escolha do nível `low` é deliberada: o DVWA está configurado para ser didático, com proteções mínimas. Em um aplicativo real, o teste precisaria considerar tokens CSRF, renovação de sessão, CAPTCHA e limites.

**Evidência:** `report/4.attack/web/screenshots/2026-12-02_09-41.png`, `2026-12-02_09-53.png`, `2026-12-02_09-55.png`; `report/4.attack/web/screencasts/screencast-attack-web-1.gif`.

### 7.5 Enumeração FTP

O Nmap já indicava vsftpd 2.3.4 e login anônimo (`_ftp-anon: Anonymous FTP login allowed (FTP code 230)`). O cliente `ftp` foi usado para validar acesso e entender o fluxo: conexão no porto 21, login `USER`/`PASS`, `230 Login successful`, `221 Goodbye`. O anônimo é um achado separado: permite entrada sem credencial, o que reduz a necessidade de brute force para obter algum acesso, mas não substitui a avaliação dos arquivos e permissões.

**Evidência:** `report/2.enum/enum-02.txt`; `report/4.attack/ftp/screenshots/2026-12-01_17-47.png` (validação interativa).

### 7.6 Serviços abertos fora do escopo

Os serviços de SSH, Telnet, MySQL, PostgreSQL, VNC, Tomcat, NFS e outros não foram atacados. Eles merecem menção porque a mesma lógica de credenciais fracas poderia se aplicar. Por exemplo:

- SSH com autenticação de senha e versão antiga seria um alvo viável; a mitigação é autenticação por chave, desabilitar senha, `fail2ban` e atualização.
- Telnet transmite credenciais em texto claro; substituir por SSH é obrigatório em qualquer rede real.
- MySQL/PostgreSQL com senhas fracas e `root` sem senha são falhas comuns; testar exigiria escopo adicional.
- VNC sem senha ou com senha fraca expõe acesso gráfico; usar SSH tunnel/TLS e autenticação forte.
- Tomcat/Apache com aplicações desatualizadas têm riscos próprios; patch e gestão de configuração.

Esses itens são “fora do escopo”, não “seguros”. O relatório os registra para mostrar a superfície total e evitar a conclusão equivocada de que só FTP/SMB/web importam.

---

## 8. Fase 3 — Wordlists

### 8.1 Objetivo

Reduzir o espaço de busca para credenciais plausíveis, usando informação obtida na enumeração e conhecimento de padrões humanos. Uma wordlist mal construída ou genérica demais aumenta ruído e tempo; uma wordlist bem curada pode acertar rapidamente.

### 8.2 Usuários

**`users.lst` (14 contas).** Derivado da saída do `enum4linux` e da lista `output_cleaned.txt` gerada por `clean_users.py`. O script lê o arquivo, mantém linhas que começam com `index:`, extrai a conta de `Account:`/`Name:` e grava uma lista limpa. O `users.lst` final seleciona 14 contas relevantes:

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

Essa seleção reduz o ruído em relação às 36 contas descobertas. Contas de sistema (`bin`, `daemon`, `sys`, `sync`, etc.) podem não ter login interativo ou podem ser muito restritivas; contas como `msfadmin`, `user`, `ftp`, `service` e `root` são prioridades.

**`users_web.lst` (25 contas).** Lista para o alvo web, incluindo `admin`, `manager`, `apc`, `vagrant`, `system`, `newuser`, `cisco`, `xampp-dav-unsecure`, `wampp`, `security`, entre outros. Mistura nomes comuns e contas de aplicação; é uma wordlist de uso amplo, não derivada de uma enumeração web formal. Isso é uma limitação: ela inclui nomes que podem não existir no alvo, mas isso é aceitável porque o Medusa apenas registra falhas e continua.

**`users_folder.lst` (10.355 linhas; 10.352 únicas).** Lista com prefixo `~` (`~root`, `~msfadmin`, `~user`, etc.), típica de wordlists de diretórios/home directories. Não foi usada nos ataques de credenciais registrados; serviria para enumeração de pastas (por exemplo, FTP/HTTP) e exploração de *path* em contextos autorizados. Incluí-la no inventário evita a impressão de que todos os arquivos foram usados no brute force.

### 8.3 Senhas

**`passwords.lst` / `passwords_web.lst` (1.723 linhas).** Listas curadas de senhas comuns, variações e nomes de conta. A presença de `msfadmin`, `root`, `user`, `service` e `ftp` explica os acertos “senha = usuário” no FTP. A lista termina com `password`; contém também `welcome123` (linha 1.543) e `Admin` (maiúscula). A repetição entre as duas listas é intencional: uma é usada no ataque geral e outra no alvo web, mantendo a mesma base de senhas fortes/fracas relevantes.

**`passwords_smb.lst` (18 linhas).** Lista curta para *spraying*:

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

Ela combina senhas numéricas comuns, nomes de serviço/conta e uma senha corporativa típica (`welcome123`). O formato “18 senhas × 14 usuários” é ideal para *spraying*: poucas senhas, muitos usuários, poucas tentativas por conta.

![Script de limpeza de usuários (clean_users.py)](report/3.wordlists/screenshots/2026-12-01_12-44_1.png)

![Saída limpa de usuários](report/3.wordlists/screenshots/2026-12-01_12-46.png)

![Criação/limpeza de wordlists no Kali](report/3.wordlists/screenshots/2026-12-01_12-52.png)

**Como as listas foram criadas/limpas:** o material original mostra a criação de uma wordlist de senhas com base em listas do Kali e na adição dos nomes de usuário; também mostra a limpeza da lista de usuários do `enum4linux`. A prática recomendada é:

1. começar com uma lista pública/comum;
2. adicionar nomes de usuário, nomes de empresa, anos, versões e variações conhecidas;
3. remover duplicatas e linhas inválidas;
4. revisar por política (se a organização exige complexidade, incluir variações; se usa *passphrases*, incluir frases);
5. testar alguns pares conhecidos em um ambiente controlado para validar o comando;
6. registrar o tamanho e a origem.

> **Cuidado:** listas de vazamentos contêm dados pessoais. Em um teste real, use apenas listas autorizadas/tratadas adequadamente, armazene com criptografia e não as distribua. No laboratório, as listas são comuns/fictícias.

### 8.4 Uso no Medusa

O Medusa cruza `-U` e `-P` por padrão: para cada usuário, testa todas as senhas (produto cartesiano). Isso é eficiente para listas pequenas/médias, mas pode gerar volume enorme. Alternativas:

- `-u` + `-P`: um usuário contra muitas senhas (força bruta por conta).
- `-U` + `-p`: muitos usuários contra uma senha (*spraying*).
- `-C`: arquivo de combinações `host:user:password`, útil quando há pares específicos.
- `-e s`: testa automaticamente senha = usuário (útil para o padrão observado aqui).
- `-f`/`-F`: parar após o primeiro acerto (por host/globalmente), reduzindo ruído e tráfego.

No FTP e no web, foram usadas listas completas (`-U` + `-P`), sem parada automática, para cobrir o espaço. No SMB, foi usada a estrutura de *spraying* com `-p` em loop e `-U` para os usuários. Isso ilustra a escolha de estratégia conforme a hipótese: “há muitas senhas fracas por conta?” (FTP/web) vs. “há uma senha comum compartilhada por muitas contas?” (SMB).

---

## 9. Fase 4 — Ataques de força bruta

> Todos os ataques abaixo foram executados no laboratório isolado, com autorização do exercício. As credenciais são fictícias. Os comandos são reproduzíveis com os mesmos alvos/listas, mas devem ser usados apenas em ambientes autorizados.

### 9.1 FTP

#### Introdução e objetivo

O FTP é o primeiro alvo porque é simples, usa credenciais em texto claro e é um serviço clássico de exposição acidental. O objetivo é testar as 14 contas de `users.lst` contra as 1.723 senhas de `passwords.lst`, usando o módulo `ftp` da Medusa, com 6 testes concorrentes e saída filtrada para acertos.

#### Comando

```bash
medusa -h 192.168.122.201 \
  -U users.lst \
  -P passwords.lst \
  -M ftp \
  -t 6 \
  -v 4
```

**Parâmetros:**

- `-h 192.168.122.201`: alvo FTP.
- `-U users.lst`: 14 usuários.
- `-P passwords.lst`: 1.723 senhas.
- `-M ftp`: módulo FTP.
- `-t 6`: até 6 testes concorrentes.
- `-v 4`: mostra mensagens de “ACCOUNT FOUND” (acertos), reduzindo o ruído.

O comando calcula um espaço de busca de 14 × 1.723 = 24.122 pares. Não se assume que todas as combinações tenham sido tentadas em uma única execução; o arquivo de resultado consolida acertos de execuções entre 15:07 e 17:39.

#### Resultado

O arquivo `report/4.attack/ftp/ftp-result.txt` registra:

```text
2026-12-01 15:07:15 ACCOUNT FOUND: [ftp] Host: 192.168.122.201 User: msfadmin Password: msfadmin [SUCCESS]
2026-12-01 15:19:46 ACCOUNT FOUND: [ftp] Host: 192.168.122.201 User: user Password: user [SUCCESS]
2026-12-01 17:11:05 ACCOUNT FOUND: [ftp] Host: 192.168.122.201 User: service Password: service [SUCCESS]
2026-12-01 17:39:53 ACCOUNT FOUND: [ftp] Host: 192.168.122.201 User: ftp Password: 10foot [SUCCESS]
```

**Quatro credenciais válidas:**

| Usuário | Senha | Padrão observado |
|---|---|---|
| `msfadmin` | `msfadmin` | senha = usuário |
| `user` | `user` | senha = usuário |
| `service` | `service` | senha = usuário |
| `ftp` | `10foot` | senha temática/fraca, não igual ao usuário |

#### Validação

O material inclui a sessão interativa no cliente FTP:

```text
ftp 192.168.122.201
Connected to 192.168.122.201.
220 (vsFTPd 2.3.4)
Name (192.168.122.201:kali): ftp
331 Please specify the password.
Password:
230 Login successful.
Remote system type is UNIX.
Using binary mode to transfer files.
ftp> exit
221 Goodbye.
```

E outra sessão com `msfadmin`/`msfadmin`, também com `230 Login successful`. A validação é independente do Medusa: o cliente FTP recebe o `230` do servidor. Isso confirma que o “ACCOUNT FOUND” é real, e não um falso positivo de sinal de resposta.

#### Interpretação

- Três dos quatro acerts são “senha = usuário”; a quarta usa `10foot`, uma senha temática/fraca. A lista de senhas continha os nomes de usuário, o que explica os acerts.
- O FTP permite login anônimo (detectado pelo Nmap), o que é uma falha adicional: mesmo sem brute force, haveria acesso anônimo. O brute force, portanto, não é a única falha; ele comprova a fraqueza das credenciais válidas.
- O vsftpd 2.3.4 é uma versão antiga e com vulnerabilidades conhecidas; o laboratório foca em credenciais, mas a versão é um risco separado.
- Não foi possível, com as evidências, afirmar qual arquivo o usuário poderia acessar; a validação mostrou login bem-sucedido, não listagem/leitura de conteúdo. Em um teste real, o próximo passo seria avaliar permissões e dados (dentro do escopo).

**Evidência:** `report/4.attack/ftp/ftp-result.txt`; `report/4.attack/ftp/screenshots/2026-12-01_15-44.png`, `2026-12-01_17-20.png`, `2026-12-01_17-47.png`, `Screenshot_2026-12-01_17_41_46.png`; `report/4.attack/ftp/screencasts/screencast-attack-ftp.gif`.

![Resultado do ataque FTP e validação interativa](report/4.attack/ftp/screenshots/2026-12-01_17-47.png)

#### Mitigação específica

- Desativar FTP se não for necessário; usar SFTP/SSH ou FTPS.
- Desabilitar login anônimo e contas de serviço com login interativo desnecessário.
- Senhas longas, únicas e armazenadas em cofre; proibir senha = usuário.
- Chroot e permissões mínimas; registrar/alertar logins anônimos e falhas repetidas.
- Patch/mitigação da versão do vsftpd; monitorar tráfego e tentativas de autenticação.
- Se precisar de FTP legacy, usar TLS, firewall de origem e *rate limiting*.

### 9.2 SMB

#### Introdução e objetivo

O SMB é o alvo mais interessante do laboratório porque a enumeração forneceu usuários, shares e uma política de senha fraca. O objetivo aqui não é a força bruta clássica de uma conta, mas o **password spraying**: testar uma senha por rodada contra a lista de 14 usuários, repetindo para cada uma das 18 senhas de `passwords_smb.lst`. Isso simula uma abordagem realista para evitar bloqueios por conta e explorar o uso de senhas comuns.

#### Comando

O comando usado foi um laço `while read`:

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

**Parâmetros:**

- `-U users.lst`: 14 usuários.
- `-p "$password"`: uma senha por rodada (a variável vem do arquivo).
- `-M smbnt`: módulo SMB.
- `-t 2`: apenas 2 testes concorrentes, reduzindo a carga e o ruído.
- `-v 4`: mostra acertos.
- `-b`: suprime o banner da Medusa, deixando o log mais limpo.

Cada rodada testa uma senha contra os 14 usuários; com 18 senhas, o máximo é 18 × 14 = 252 testes de credencial. O laço não para no primeiro acerto; ele continua, o que permite encontrar mais de uma credencial. Em uma execução real, `-f`/`-F` ou uma verificação de resultado pode ser usada para parar, dependendo do objetivo.

#### Resultado

O arquivo `report/4.attack/smb/smb-result.txt`:

```text
2026-12-02 12:29:14 ACCOUNT FOUND: [smbnt] Host: 192.168.122.201 User: msfadmin Password: msfadmin [SUCCESS (ADMIN$ - Access Allowed)]
2026-12-02 12:29:18 ACCOUNT FOUND: [smbnt] Host: 192.168.122.201 User: user Password: user [SUCCESS (ADMIN$ - Access Allowed)]
```

**Duas credenciais válidas:**

| Usuário | Senha | Mensagem do Medusa |
|---|---|---|
| `msfadmin` | `msfadmin` | `ADMIN$ - Access Allowed` |
| `user` | `user` | `ADMIN$ - Access Allowed` |

#### Validação

O material registra a validação com `smbclient`:

```bash
smbclient //192.168.122.201/ADMIN$ \
  -U "WORKGROUP\user" \
  [--option='client min protocol=NT1']
```

A saída esperada/registrada é “login successful”. O parâmetro opcional `--option='client min protocol=NT1'` é um trabalho de compatibilidade para SMB antigo; em ambientes modernos, não é recomendado e pode reduzir segurança. O importante é que o `smbclient` validou o par `user`/`user` no share `ADMIN$`.

> **Sobre `ADMIN$ - Access Allowed`:** essa mensagem indica que a sessão SMB foi capaz de acessar o compartilhamento `ADMIN$` (compartilhamento administrativo). Em um domínio Windows, isso poderia sugerir privilégios elevados; em um host Samba em workgroup, como o Metasploitable, **não** deve ser interpretado automaticamente como “Domain Admin”. O achado relevante é a existência de acesso ao share administrativo sem controles efetivos e o uso de credenciais fracas. A escalada de privilégios não foi demonstrada.

#### Interpretação

- O *spraying* funcionou porque a lista de senhas continha os próprios nomes de usuário (`msfadmin`, `user`) e porque não há limite de bloqueio de conta.
- Os dois acerts ocorrem em 12:29:14 e 12:29:18, apenas 4 segundos de diferença. Isso é compatível com rodadas rápidas do laço, mas os logs consolidados não permitem determinar com certeza se os dois aceram na mesma rodada ou em rodadas consecutivas; o importante é que ambos foram encontrados com senhas iguais aos usuários.
- A mensagem `ADMIN$ - Access Allowed` é um achado de configuração/permissões, não apenas de senha. Combinada com o share `tmp` acessível e a política mínima de 5 caracteres, ela descreve um ambiente com autenticação fraca e controle de acesso frouxo.
- O SMB usa NTLM/SMBv1 legado; a assinatura de mensagem está desabilitada (ver `enum-02`). Isso aumenta o risco de manipulação/cego e é uma falha independente do brute force.

**Evidência:** `report/4.attack/smb/smb-result.txt`; `report/4.attack/smb/screenshots/2026-12-02_12-19.png`; `report/4.attack/smb/screencasts/screencast-attack-smb.gif`.

![Laço de password spraying em SMB](report/4.attack/smb/screenshots/2026-12-02_12-19.png)

#### Mitigação específica

- Desativar SMBv1 e desabilitar protocolos/níveis antigos não necessários; manter SMB signing habilitado/exigido.
- Restringir 139/445 por firewall/segmentação; não expor SMB à internet nem a redes não confiáveis.
- Desabilitar sessões nulas, compartilhamentos administrativos desnecessários e `IPC$` fora do necessário.
- Senhas longas/únicas; *LAPS* para contas de serviço; bloqueio de conta com *backoff* cuidadoso (para não virar DoS).
- Patch/mitigação do Samba/Windows; auditoria de shares e permissões; princípio do menor privilégio.
- Monitorar eventos de logon/logoff (4624/4625), acessos a shares (5140/5145), falhas de autenticação NTLM e padrões de *spraying* (muitos usuários, poucas tentativas por conta, mesma senha).
- Onde possível, MFA/credenciais federadas; em AD, políticas robustas e gestão de credenciais privilegiadas.

### 9.3 Aplicação web (DVWA)

#### Introdução e objetivo

O alvo web é o DVWA, configurado em `low`. O objetivo é testar o formulário de *brute force* em `/dvwa/vulnerabilities/brute/` com 25 usuários e 1.723 senhas, usando o módulo `web-form` da Medusa. Diferente de FTP/SMB, o web-form exige entender a requisição: método, caminho, nomes dos campos, sinal de falha e cookies.

#### Reconhecimento do formulário

A análise com DevTools mostrou:

- URL: `http://192.168.122.201/dvwa/vulnerabilities/brute/`;
- campos: `username`, `password`, `Login`;
- método usado no teste: `GET` (o DVWA aceita; em muitos apps o login é POST);
- mensagem de falha: `Username and/or password incorrect.`;
- cookie: `PHPSESSID=...; security=low`;
- área restrita: “Welcome to the password protected area admin” após login válido.

O módulo `web-form` usa a opção `FORM-DATA` no formato `<MÉTODO>?<campo1>=<valor1>&<campo2>=<valor2>...`. O Medusa insere automaticamente o candidato de usuário no primeiro campo (`username=`) e o candidato de senha no segundo (`password=`); o restante (`Login=Login`) é fixo. Por isso, a variável `get?username=&password=&Login=Login` é válida: os campos estão vazios na template e o módulo preenche com o candidato.

#### Comando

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

**Explicação:**

- `-U wordlists/users_web.lst`: 25 usuários.
- `-P wordlists/passwords_web.lst`: 1.723 senhas.
- `-M web-form`: módulo de formulário web.
- `-m FORM:"/dvwa/vulnerabilities/brute/"`: caminho do formulário.
- `-m FORM-DATA:"get?..."`: método GET e campos; o módulo preenche usuário/senha.
- `-m DENY-SIGNAL:"..."`: se o texto de falha estiver na resposta, a tentativa é negativa; se não estiver, é marcada como acerto.
- `-m CUSTOM-HEADER:"Cookie: ..."`: fixa o cookie de sessão e o nível `low` (necessário porque o teste foi feito em modo low e o cookie foi copiado do navegador).
- `-t 6`: 6 testes concorrentes.
- `-v 4`: acertos apenas.

O espaço de busca é 25 × 1.723 = 43.075 pares. O log registra um acerto em `2026-12-02 10:41:10`.

#### Tentativas iniciais e correções

O material registra dois aprendizados importantes:

1. **Tentativa comparativa com Hydra.** Antes de migrar para o Medusa, um teste com Hydra usando `http-post-form` contra `/dvwa/login.php` e o sinal `Login failed` foi executado. A captura (`2026-12-01_19-39.png`) mostra a mensagem “ataque bem sucedido”; o print não expõe o par credenciado. A credencial efetivamente confirmada depois, no Medusa e no acesso à área restrita, foi `admin`/`password`. Isso ilustra que a vulnerabilidade não é exclusiva da Medusa e que o sinal de resposta precisa ser correto.
2. **Erros 301/381 e ajuste de parâmetros.** A primeira execução do Medusa no formulário gerou erros como “error code 301” e “error code 381”, indicando problemas de resposta/redirecionamento ou de configuração do formulário/cookie. O ajuste incluiu o caminho exato, o nível `security=low` (minúsculas, coerente com o cookie), um novo `PHPSESSID` e a confirmação do sinal de negativa. A execução correta produziu o acerto.

> **Nota sobre o cookie:** o `PHPSESSID` é um segredo de sessão. Em um relatório real, mascarize o valor. Aqui ele é mantido por ser evidência do teste, mas não deve ser copiado para ambientes reais. Além disso, fixar um cookie pode funcionar apenas se o aplicativo não renovar a sessão a cada tentativa; é uma limitação do cenário DVWA low.

#### Resultado

Arquivo `report/4.attack/web/web-app-result.txt`:

```text
Medusa v2.3 [http://www.foofus.net] (C) JoMo-Kun / Foofus Networks <jmk@foofus.net>

2026-12-02 10:41:10 ACCOUNT FOUND: [web-form] Host: 192.168.122.201 User: admin Password: password [SUCCESS]
```

**Credencial válida:** `admin` / `password`.

#### Validação

O material mostra o acesso à área restrita do DVWA após o acerto:

```text
Vulnerability: Brute Force
Login
Username:
Password:
(Login)

Welcome to the password protected area admin
```

A mensagem “Welcome to the password protected area admin” confirma que o usuário `admin` autenticou e acessou a área protegida. Isso é validação independente do Medusa: a aplicação mesma exibe a mensagem de boas-vindas. Não houve exploração de vulnerabilidades adicionais após o login; o teste parou na comprovação do acesso.

#### Interpretação

- A senha `password` é uma das mais fracas e previsíveis; o usuário `admin` é o padrão. A combinação está nas listas e é o tipo de acerto que a curadoria do *wordlist* busca.
- O formulário não tem bloqueio/rate limiting no nível `low`; o Medusa conseguiu testar combinações rapidamente com 6 threads, e o log registra o acerto em `2026-12-02 10:41:10`.
- O sinal de falha é genérico (“Username and/or password incorrect.”), o que é bom para não revelar se o usuário existe; mas a ausência de bloqueio e a senha fraca são suficientes.
- O cookie fixo e o nível `low` simplificaram o teste. Em produção, a renovação de sessão, tokens CSRF, CAPTCHA e MFA podem inviabilizar o ataque automatizado simples.
- O DVWA é deliberadamente vulnerável; o achado é didático. Em um aplicativo real, acesso a `admin` com essa senha seria crítico, dependendo do que a área restrita expõe.

**Evidência:** `report/4.attack/web/web-app-result.txt`; `report/4.attack/web/screenshots/2026-12-02_09-41.png`, `2026-12-02_09-53.png`, `2026-12-02_09-55.png`, `2026-12-02_09-59.png`, `2026-12-02_10-01.png`, `2026-12-02_10-03.png`, `2026-12-02_10-05.png`, `2026-12-02_10-31.png`, `2026-12-02_10-34.png`, `2026-12-02_10-39.png`, `2026-12-02_10-43.png`, `2026-12-02_10-49.png`, `2026-12-02_10-51.png`; `report/4.attack/web/screencasts/screencast-attack-web-1.gif`, `screencast-attack-web-2.gif`, `screencast-attack-web-3.gif`.

![Resultado do ataque web](report/4.attack/web/screenshots/2026-12-02_10-49.png)

![Área restrita do DVWA após o login](report/4.attack/web/screenshots/2026-12-02_10-51.png)

#### Mitigação específica

- Rate limiting e bloqueio de conta com *backoff* exponencial; cuidado para não criar DoS contra usuários legítimos.
- MFA, especialmente para contas administrativas; senhas longas/únicas; remover contas e senhas padrão.
- Manter o DVWA fora de produção e em rede isolada; em aplicações reais, usar framework atualizado, proteção CSRF, cookies `Secure`/`HttpOnly`/`SameSite`, HTTPS e cabeçalhos de segurança.
- Monitorar tentativas de login por IP/usuário/usuário global; alertar para *spraying* e para senhas comuns; registrar sem expor segredos.
- Usar WAF/regra de proteção, CAPTCHA quando apropriado, e limitar a taxa por sessão/IP/conjunto de IPs.
- Validar que a mensagem de erro não vaza informações desnecessárias (o DVWA usa mensagem genérica, o que é correto; a falha não é aqui).
- Testar após a mitigação com as mesmas listas, em ambiente controlado, para verificar se o bloqueio/MFA efetivamente impedem o acerto.

### 9.4 Comparação dos três ataques

| Critério | FTP | SMB | Web (DVWA) |
|---|---|---|---|
| Protocolo/porta | FTP/21 | SMB/139 e 445 | HTTP/80, `/dvwa/vulnerabilities/brute/` |
| Módulo Medusa | `ftp` | `smbnt` | `web-form` |
| Estratégia | Força bruta (14 × 1.723) | *Spraying* (18 senhas × 14 usuários) | Força bruta (25 × 1.723) |
| Threads | 6 | 2 | 6 |
| Acertos | 4 | 2 | 1 |
| Credenciais | `msfadmin`, `user`, `service`, `ftp/10foot` | `msfadmin`, `user` | `admin/password` |
| Validação | Login FTP interativo | `smbclient` “login successful” | Área restrita do DVWA |
| Fraqueza principal | Credenciais fracas, anônimo, texto claro | Credenciais = usuário, sem bloqueio, SMB antigo/assinatura desabilitada | Senha padrão/fraca, sem bloqueio, nível low |
| Impacto no laboratório | Acesso a conta FTP | Acesso a conta SMB/share | Acesso à área restrita web |

**Leitura comparativa:** o FTP foi o mais “fácil” em número de acertos porque o alvo tinha várias contas com senha = usuário e a lista de senhas as incluía. O SMB é o mais revelador do ponto de vista defensivo: a enumeração mostrou a política fraca antes do ataque, e o *spraying* encontrou duas contas com poucas tentativas por conta. O web é o mais direto do ponto de vista de aplicação: uma senha padrão e um formulário sem proteção bastaram. Em todos os casos, a combinação de **credencial fraca + ausência de controle de tentativas + serviço exposto** foi decisiva.

### 9.5 Falsos positivos, negativos e limitações

- **Falsos positivos:** todos os acertos foram validados por um segundo método (login FTP, `smbclient`, área restrita). Não houve acerto sem validação.
- **Falsos negativos:** não são esperados neste contexto porque os alvos não têm bloqueio e as listas incluem as credenciais. Um resultado negativo em um teste real não prova segurança; pode indicar lista insuficiente, bloqueio, sinal de resposta incorreto ou limite de tentativas.
- **Limitações:** ambiente único e controlado; credenciais conhecidas; sem tráfego real; sem MFA/lockout no alvo; sem avaliação concluintes de detecção/response; sem medição confiável de *throughput*; logs consolidados podem incluir múltiplas execuções; o material original tem inconsistências de IP e de extensões em algumas capturas. O relatório corrige o que é possível e registra o que é incerto.
- **Escopo:** não se explorou vulnerabilidades de serviço, movimentação lateral, escalada ou exfiltração. O “impacto” descrito é o acesso à conta/share/área restrita, não um ataque corporativo completo.

### 9.6 Matriz de achados e severidade

A tabela abaixo separa **achado** de **linha de log**: cada `ACCOUNT FOUND` é um teste bem-sucedido, não um achado novo. Os achados são agrupados por serviço e por causa raiz; F-04 é transversal e não é um acerto adicional. A matriz contém 6 achados, não 7: as 7 linhas de log foram agrupadas nessas categorias.

**Escala de severidade (impacto potencial se o achado estivesse exposto a uma rede não confiável):**

- **Crítica:** exploração remota sem interação, comprometimento total de host/dados ou privilégio administrativo amplo. Não há base para classificá-la neste laboratório: não houve exploração de serviço, escalada de privilégios nem exfiltração.
- **Alta:** credenciais válidas de conta privilegiada/área restrita, acesso a share administrativo ou falha que permite acesso sem exploração de software.
- **Média:** acesso limitado, exposição de informação ou condição de risco dependente de configuração/permissões.
- **Baixa:** higiene/configuração com impacto imediato baixo.
- **Não avaliado:** evidência insuficiente.

> A severidade é potencial, não o impacto real do laboratório isolado. O material não contém dados de produção, nem prova de acesso a conteúdo; por isso não uso “Crítica”. A coluna “Confiança” indica o grau de suporte das evidências (Alta/Média), não a severidade.

| ID | Achado | Serviço/contexto | Evidência | Severidade | Confiança | Por que essa severidade | Mitigação prioritária |
|---|---|---|---|---|---|---|---|
| F-01 | Credenciais fracas e previsíveis em FTP (três “senha = usuário” e uma temática `10foot`) | FTP/21 | `ftp-result.txt`: 4 acertos; validação `230` com cliente `ftp` | Alta | Alta | Quatro contas válidas, três no padrão mais previsível; texto claro e login anônimo agravam o impacto potencial. | Desativar FTP ou usar SFTP/FTPS; desabilitar anônimo; senhas longas/únicas; MFA; monitorar. |
| F-02 | Credenciais fracas e *spraying* em SMB (senha = usuário) e configuração legada/permissiva | SMB/139-445 | `smb-result.txt`: 2 acertos; `ADMIN$ - Access Allowed`; enum4linux: mínimo 5, complexidade desabilitada, sem lockout; `message_signing disabled` | Alta | Alta | Duas contas válidas com senha = usuário e acesso a share administrativo; SMBv1/assinatura desabilitada aumentam o risco; não foi demonstrado Domain Admin nem escalada. | Desativar SMBv1; exigir signing; patch; revisar shares; senhas longas/únicas; bloqueio/*backoff*; monitorar. |
| F-03 | Admin padrão/fraco no formulário DVWA e ausência de proteção no nível `low` | Web/80 — DVWA `/dvwa/vulnerabilities/brute/` | `web-app-result.txt`: 1 acerto `admin/password`; acesso à área restrita; nível `low` sem lockout | Alta | Alta | Conta administrativa com senha previsível e sem rate limiting no nível `low`; é didático, mas modela uma falha comum em produção. | Remover credenciais padrão; rate limiting/*lockout* com *backoff*; MFA; atualizar/isolar o DVWA; monitorar. |
| F-04 | Padrão transversal: credenciais reutilizadas entre serviços e ausência de bloqueio/rate limiting | FTP, SMB e Web | 7 linhas / 5 pares únicos; `msfadmin` e `user` repetidos em FTP e SMB; SMB sem lockout; DVWA `low` sem lockout; FTP sem bloqueio observado | Alta | Alta | A reutilização amplia o raio de ataque: uma credencial comprometida em um serviço pode valer em outro; a ausência de limite permite testar volume. Não é um acerto adicional; é o fator que conecta os três serviços. | Senhas únicas por serviço; MFA; rate limiting/*backoff*; bloqueio com cuidado para não causar DoS; monitorar *spraying* e falhas. |
| F-05 | Exposição excessiva de serviços desnecessários (23 portas, incluindo Telnet, SSH antigo, MySQL/PostgreSQL, VNC, Tomcat etc.) | Host inteiro | Nmap/`enum-01`/`enum-02`: 23 portas abertas; inventário de serviços | Média | Alta | A superfície aumenta a chance de descoberta e de exploração futura; neste teste não todas as portas foram exploradas. É um achado de exposição/higiene, não de comprometimento. | Inventário e descomissionamento; firewall/segmentação; patch; desativar serviços não usados; monitorar exposição. |
| F-06 | Falta de detecção/response (evidência limitada) | Host/serviços | Material não inclui alertas/SIEM de monitoramento nem logs de defesa; há apenas logs de ataque; execuções concluídas sem bloqueio registrado | Média (estimativa; não comprovada) | Média | A ausência de alertas no material não prova que não haja monitoramento; é uma lacuna de evidência. Ainda assim, a falta de detecção testada é uma falha de defesa. | Logs centralizados/SIEM; alertas para falhas repetidas, *spraying* e sucesso incomum; testar detecção; plano de resposta. |

**Resumo por severidade:** 4 Alta (F-01 a F-04), 2 Média (F-05 e F-06), 0 Crítica e 0 Baixa. F-06 é uma lacuna de evidência, não um achado comprovado. A tabela não soma os 7 acertos: ela agrupa as 7 linhas de log em 6 categorias de achado.

---

## 10. Resultados consolidados

A matriz de achados com severidade está na seção 9.6. A tabela abaixo foca contagens, estratégias e espaços de busca.

| Serviço | Usuários | Senhas | Espaço de busca | Acertos | Credenciais | Validação |
|---|---:|---:|---:|---:|---|---|
| FTP | 14 | 1.723 | 24.122 | 4 | `msfadmin/msfadmin`, `user/user`, `service/service`, `ftp/10foot` | Login FTP `230` |
| SMB | 14 | 18 (spray) | ≤ 252 | 2 | `msfadmin/msfadmin`, `user/user` | `smbclient` “login successful” |
| Web | 25 | 1.723 | 43.075 | 1 | `admin/password` | Área restrita DVWA |
| **Total** | — | — | — | **7** | **5 pares únicos** | 3/3 validados |

**Observações importantes:**

- Há **7 linhas de sucesso**, mas apenas **5 pares usuário/senha únicos**: `msfadmin/msfadmin` e `user/user` aparecem em FTP e SMB; `service/service`, `ftp/10foot` e `admin/password` são exclusivos. Isso não é um erro; é o mesmo par sendo testado em dois serviços.
- O SMB não é um produto cartesiano de 14 × 1.723: são 18 rodadas de *spraying*, no máximo 252 testes. A comparação de “taxa de acerto” entre serviços é ilustrativa, não estatisticamente rigorosa.
- Os acertos foram concentrados em credenciais previsíveis: senha = usuário ou senha muito comum. Nenhum acerto exigiu explorar uma vulnerabilidade de software.
- A validação de 3/3 reforça a qualidade da evidência: o Medusa encontrou, e o serviço confirmou.

### 10.1 Taxas ilustrativas

| Serviço | Acertos / espaço | Taxa |
|---|---:|---:|
| FTP | 4 / 24.122 | ~0,017% |
| SMB | 2 / 252 | ~0,79% |
| Web | 1 / 43.075 | ~0,0023% |

Essas taxas **não** são probabilidades gerais de sucesso; dependem das listas, do alvo e da estratégia. Elas mostram apenas que, neste laboratório, poucas tentativas bastaram quando a credencial estava na lista e não havia bloqueio. O SMB tem a maior taxa porque a estratégia de *spraying* testa uma senha por conta e a lista contém nomes de usuário; o web tem a menor porque a lista é grande e o acerto é uma combinação específica.

---

## 11. Análise de riscos e discussão

### 11.1 Achados principais

1. **Credenciais fracas e previsíveis.** Senha = usuário em várias contas; `password`, `welcome123` e variações nas listas. Isso é a causa raiz dos acertos.
2. **Ausência de bloqueio/rate limiting.** O alvo não interrompeu a autenticação após falhas; o Medusa poderia testar volumes altos. A política SMB tem “Account Lockout Threshold: None”.
3. **Serviços expostos e desnecessários.** FTP anônimo, SMB legado, Telnet, SSH antigo, MySQL/PostgreSQL, VNC, Tomcat etc. Em um ambiente real, a exposição de todos esses serviços amplia a superfície.
4. **Configuração SMB fraca.** Assinatura de mensagem desabilitada, shares `tmp`/`ADMIN$`/`IPC$`, política mínima de 5 caracteres, complexidade desabilitada.
5. **Aplicação web em modo low com credenciais padrão.** O DVWA é didático, mas o cenário reproduz um erro comum: conta `admin` com senha `password`, sem proteção contra brute force.
6. **Falta de detecção/response.** O material não inclui alertas bloqueando a execução; o foco é a autenticação, não a detecção. Em um ambiente real, monitoração seria parte da defesa.

### 11.2 Causa raiz

A causa raiz não é a Medusa. É a combinação de:

- **fator humano/organizacional:** senhas reutilizadas, previsíveis, iguais a nomes de usuário, sem política efetiva;
- **falha de configuração:** serviços expostos, anônimo habilitado, SMB sem assinatura, aplicação em modo vulnerável;
- **falha de controle:** ausência de rate limiting/bloqueio, MFA, monitoração e gestão de credenciais;
- **falha de ciclo de vida:** versões antigas (vsftpd 2.3.4, Samba 3.0.20, OpenSSH 4.7, Apache 2.2.8, MySQL 5.0, PostgreSQL 8.3, Tomcat 5.5) sem patch.

A força bruta é o “veículo”; a fragilidade é o “combustível”.

### 11.3 Impacto

- **FTP:** acesso a contas FTP; possível acesso a arquivos/diretivos, dependendo das permissões. O texto claro permite escuta se a rede for comprometida. O anônimo agrava.
- **SMB:** acesso a shares e contas; `ADMIN$` acessível; possibilidade de movimentação lateral e leitura/escrita dependendo das permissões. No laboratório, a validação foi login; não se demonstrou leitura/escrita de dados sensíveis.
- **Web:** acesso à área restrita como `admin`; dependendo da aplicação, isso pode incluir dados, funcionalidades administrativas ou outros ativos. O DVWA é um sandbox; em produção, o impacto poderia ser crítico.

O impacto de negócio depende do que essas contas/ shares acessam. Um serviço de arquivo pode ser baixo; um painel administrativo com dados de clientes é crítico. O relatório evita superestimar o impacto do laboratório e foca no vetor e nos controles.

### 11.4 O que esse laboratório não prova

- Não prova que a organização é vulnerável a ataques reais; prova que o alvo didático é vulnerável a esse vetor.
- Não quantifica o custo/benefício de cada controle; recomendações priorizam por risco e esforço.
- Não substitui um teste com dados reais, tráfego real, MFA/lockout e detectores.
- Não valida a resistência a atacantes que já tenham acesso interno, credenciais vazadas ou conhecimento profundo.
- Não cobre todos os serviços abertos; a lista é uma amostra do que estava exposto.

---

## 12. Mitigações e recomendações

### 12.1 Princípios

1. **Reduzir a superfície:** desativar serviços e portas desnecessárias; não expor FTP/SMB/SSH à internet; segmentar.
2. **Tornar a senha forte e única:** comprimento alto, únicos por serviço, verificação contra listas vazadas, evitar senha = usuário, evitar padrões previsíveis.
3. **Adicionar fator:** MFA, especialmente para admin e acesso remoto; nunca confiar apenas em senha.
4. **Limitar tentativas:** rate limiting por conta/IP/sessão, *backoff* exponencial, bloqueio com cuidado para não causar DoS; monitorar *spraying*.
5. **Corrigir configuração:** SMB signing, desabilitar anônimo, desativar SMBv1, TLS, cookies seguros, CSRF, cabeçalhos de segurança.
6. **Patrulhar e monitorar:** logs centralizados, alertas, SIEM, análise de comportamento, resposta a incidentes.
7. **Patches e gestão de ciclo de vida:** atualizar sistemas, linguagens, dependências; descontinuar versões EOL.
8. **Menor privilégio:** contas de serviço com privilégios mínimos; evitar contas interativas para serviços; *LAPS*/gestão de credenciais.

### 12.2 Recomendações por serviço

**FTP**

- Desativar FTP; adotar SFTP/SSH ou FTPS.
- Desabilitar anônimo; restringir quem pode acessar; usar *chroot* e permissões mínimas.
- Senhas fortes/únicas; contas de serviço sem login interativo; *rate limiting* e *fail2ban*.
- TLS para dados/credenciais; firewall por origem; logs/alertas.
- Patch e monitoramento de vulnerabilidades do vsftpd.

**SMB**

- Desativar SMBv1; exigir SMB signing; atualizar Samba/Windows.
- Restringir 139/445 à segmentação necessária; nunca à internet.
- Desabilitar sessões nulas; revisar shares administrativos; remover `ADMIN$`/`IPC$` se não necessários.
- Senhas longas/únicas; *LAPS*; bloqueio de conta com *backoff*; MFA onde possível.
- Monitorar 4624/4625, 5140/5145, NTLM e padrões de *spraying*; alertar para muitos usuários/uma senha.
- Auditoria de permissões e *least privilege*; eliminar contas de serviço com senhas compartilhadas.

**Web/DVWA**

- Não expor DVWA em produção; em desenvolvimento, isolar e proteger.
- Rate limiting/bloqueio de conta, MFA, CAPTCHA quando apropriado; remover contas/senhas padrão.
- Cookies `Secure`/`HttpOnly`/`SameSite`, HTTPS, CSRF tokens, cabeçalhos de segurança.
- Framework/manutenção atualizados; validação de entrada; evitar mensagens que vazem informações (a mensagem genérica do DVWA é adequada).
- Monitorar login por IP/usuário, detetar *spraying*, bloquear automatizações e registrar eventos sem expor senhas.
- Testar com *wordlists* autorizadas e reteste após correções.

**Geral (organizacional)**

- Política de senhas alinhada a NIST SP 800-63B: comprimento maior, bloqueio de senhas vazadas, sem rotação obrigatória sem motivo, MFA preferencial.
- Gestão de credenciais e *vault*; separar contas humanas/serviço; revisar acessos.
- Segmentação de rede e *least privilege*; *zero trust* onde possível.
- EDR/IDS/IPS, SIEM, alertas de login, *honeytokens* (quando adequados).
- Treinamento de usuários; conscientização sobre *phishing* e reutilização de senhas.
- Plano de resposta a incidentes; backups testados; recuperação.
- Reteste objetivo após mitigações; documentar eficácia.

### 12.2.1 Priorização

| Prioridade | Controle | Por quê |
|---|---|---|
| Crítica | MFA em contas administrativas e acesso remoto | Quebra a dependência só de senha |
| Crítica | Rate limiting/bloqueio com *backoff* | Torna o brute force lento/ruidoso |
| Alta | Eliminar senha = usuário e senhas padrão | Remove os acertos mais fáceis |
| Alta | Desativar FTP/SMB desnecessários e anônimo | Reduz exposição e superfície |
| Alta | SMB signing, desativar SMBv1, patch | Reduz risco SMB/legado |
| Média | Segmentação e firewall | Limita pivot e exposição |
| Média | Logs/alertas/SIEM | Detecta e responde |
| Média | Gestão de credenciais/*LAPS* | Evita vazamento/reutilização |
| Baixa | Cabeçalhos/cookies/CSRF | Endurece a aplicação web |

### 12.3 Como verificar se funciona

- Repita os testes em ambiente controlado após as mitigações, com as mesmas listas e parâmetros menores (ex.: 1 thread, janela curta), para confirmar que os acertos desaparecem.
- Teste MFA: a senha sozinha não deve conseguir autenticar.
- Teste bloqueio: falhas repetidas devem gerar *lockout/backoff* sem prejudicar usuário legítimo.
- Verifique logs/alertas: a tentativa deve ser detectada e, se possível, bloqueada.
- Revise configurações: anônimo FTP, SMBv1/assinatura, shares, contas padrão, exposição de portas.
- Documente o resultado e o responsável; mitigação sem verificação é apenas intenção.

---

## 13. Conclusão

O laboratório demonstrou, com evidência, que a força bruta moderna não precisa de sofisticação explícita para ser eficaz: precisa de **alvos com credenciais fracas, serviços expostos e poucos controles**. A Medusa testou FTP, SMB e um formulário web; encontrou sete acertos em linhas de log (cinco pares únicos), todos validados por um segundo meio. Os acertos mais fáceis foram “usuário = senha”; as listas eram compostas por nomes de usuário e senhas comuns como `password` (que caiu no web) e `welcome123` (presente na lista, mas sem acerto confirmado no material). A enumeração prévia forneceu os nomes de usuário e a política de senha que tornaram o ataque possível e direcionado.

Os principais aprendizados são:

1. **A força bruta é um problema de autenticação e configuração, não apenas de “força” da ferramenta.** A Medusa é simples e modular; o que fez a diferença foi a combinação de listas curadas, ausência de bloqueio e serviços sem proteção.
2. **A enumeração economiza tempo e reduz ruído.** Usuários reais, shares e política de senha direcionam o ataque; sem eles, o teste seria cego e mais barulhento.
3. **Estratégias diferentes servem a hipóteses diferentes.** FTP/web usaram busca por conta (muitas senhas); SMB usou *spraying* (uma senha, muitos usuários) para contornar bloqueios por conta. Escolher a estratégia é parte do método.
4. **Validação é inegociável.** Um “ACCOUNT FOUND” sem segunda evidência é apenas uma hipótese. Login FTP, `smbclient` e a área restrita confirmaram os achados.
5. **A defesa é em camadas.** Senha forte/única, MFA, rate limiting/bloqueio, patch, segmentação, configuração correta e monitoramento reduzem o risco de forma complementar. Nenhum controle isolado resolve o problema.
6. **O laboratório é limitado por design.** O DVWA low, o Metasploitable e as listas curtas mostram a viabilidade, não a resistência de uma organização real. Um resultado negativo não prova segurança; um resultado positivo não mede impacto real.

A conclusão prática para defensores: **as senhas continuam sendo o elo fraco quando são previsíveis e quando nada impede a tentativa repetida**. Investir em MFA, política de senhas baseada em comprimento e vazamentos, bloqueio inteligente, eliminação de serviços desnecessários e monitoração é mais eficaz do que procurar “vulnerabilidades ocultas” em serviços já expostos. O conhecimento desses ataques, feito em ambiente autorizado, permite construir detecção e defesa — que é o propósito do teste.

---

## 14. Apêndices

### Apêndice A — Comandos principais

| Fase | Comando | Objetivo |
|---|---|---|
| Descoberta | `nmap -sn 192.168.122.0/24` | Hosts ativos |
| Varredura | `nmap -sV 192.168.122.201` | Portas/serviços/versões |
| Varredura dirigida | `nmap -sV -p 21,22,80,139,445 192.168.122.201` | Confirmar alvos |
| Enumeração SMB | `sudo enum4linux -a 192.168.122.201 > output.txt` | Usuários, shares, política |
| FTP | `medusa -h 192.168.122.201 -U users.lst -P passwords.lst -M ftp -t 6 -v 4` | Força bruta FTP |
| SMB | `while read p; do medusa -h 192.168.122.201 -U users.lst -p "$p" -M smbnt -t 2 -v 4 -b; done < passwords_smb.lst` | *Spraying* SMB |
| Web | `medusa -h 192.168.122.201 -U users_web.lst -P passwords_web.lst -M web-form -m FORM:"/dvwa/vulnerabilities/brute/" -m FORM-DATA:"get?username=&password=&Login=Login" -m DENY-SIGNAL:"Username and/or password incorrect." -m CUSTOM-HEADER:"Cookie: PHPSESSID=...; security=low" -t 6 -v 4` | Força bruta no formulário |
| Validação FTP | `ftp 192.168.122.201` | Login interativo |
| Validação SMB | `smbclient //192.168.122.201/ADMIN$ -U "WORKGROUP\user"` | Login SMB |
| Validação Web | Acessar `/dvwa/` com `admin/password` | Área restrita |

> Os comandos acima são simplificados para leitura; os detalhes e cookies exatos estão nas capturas e nos arquivos de resultado. Em ambientes reais, substitua `...` por valores autorizados e nunca use credenciais reais em laboratórios não isolados.

### Apêndice B — Inventário de wordlists

| Arquivo | Linhas | Conteúdo/uso |
|---|---:|---|
| `users.lst` | 14 | Contas para FTP/SMB, extraídas/enriquecidas do `enum4linux` |
| `users_web.lst` | 25 | Contas para o formulário web |
| `users_folder.lst` | 10.355 (10.352 únicas) | Diretórios/home com prefixo `~`; auxiliar de enumeração de pastas, não usado nos ataques de credenciais |
| `passwords.lst` | 1.723 | Senhas para FTP; inclui nomes de conta e `password` |
| `passwords_web.lst` | 1.723 | Senhas para o web; mesma base do FTP |
| `passwords_smb.lst` | 18 | Senhas para *spraying* SMB |

**Observação:** os números de linhas foram conferidos nos arquivos; `users_web.lst` não termina com quebra de linha, então `wc -l` mostra 24, mas o arquivo tem **25 entradas**. `users_folder.lst` tem 10.355 linhas no arquivo, com 10.352 valores únicos após `sort -u`; a diferença é por linhas vazias/duplicadas. Esses detalhes evitam confusão ao reproduzir a contagem.

### Apêndice C — Índice de evidências

| Caminho | O que mostra |
|---|---|
| `report/1.scan/searching.txt` | Varredura de hosts; 3 ativos |
| `report/1.scan/screenshots/2026-12-01_12-07.png` | Tela da varredura de hosts |
| `report/1.scan/screencasts/screencast-scan.gif` | Screencast do scan |
| `report/2.enum/enum-01.txt` | Nmap sem versão; 23 portas abertas |
| `report/2.enum/enum-02.txt` | Nmap com versões; detalhes FTP/SSH/SMB/NFS/etc.; `message_signing disabled` |
| `report/2.enum/enum-03.txt` | Varredura dirigida 21/22/80/139/445 |
| `report/2.enum/enum-04.txt` | enum4linux: usuários, shares, política, SID |
| `report/2.enum/screenshots/*.png` | Capturas das varreduras e enum4linux |
| `report/2.enum/screencasts/*.gif` | Screencasts de ports/services/users |
| `report/3.wordlists/*.lst` | Wordlists de usuários/senhas |
| `report/3.wordlists/screenshots/*.png` | enum4linux, `clean_users.py`, `output_cleaned.txt`, criação de listas |
| `report/3.wordlists/screencasts/screencast-create-wordlists.gif` | Criação/limpeza de wordlists |
| `report/4.attack/ftp/ftp-result.txt` | 4 acertos FTP |
| [report/4.attack/_ftp_attack.md](report/4.attack/_ftp_attack.md) | Anexo técnico detalhado do ataque FTP |
| `report/4.attack/ftp/screenshots/*.png` | Comando, acertos e validação FTP |
| `report/4.attack/ftp/screencasts/screencast-attack-ftp.gif` | Screencast do ataque FTP |
| `report/4.attack/smb/smb-result.txt` | 2 acertos SMB |
| [report/4.attack/_smb_attack.md](report/4.attack/_smb_attack.md) | Anexo técnico detalhado do ataque SMB |
| `report/4.attack/smb/screenshots/2026-12-02_12-19.png` | Laço de spraying SMB |
| `report/4.attack/smb/screencasts/screencast-attack-smb.gif` | Screencast do ataque SMB |
| `report/4.attack/web/web-app-result.txt` | 1 acerto web (`admin/password`) |
| [report/4.attack/_web_attack.md](report/4.attack/_web_attack.md) | Anexo técnico detalhado do ataque web |
| `report/4.attack/web/screenshots/*.png` | Reconhecimento, módulos, erros, acerto e validação |
| `report/4.attack/web/screencasts/*.gif` | Screencasts do ataque web (1 a 3) |
| `report/4.attack/README.md` | Índice e resumo dos três ataques |
| `images/medusa-intruder.jpg`, `images/ataque-da-medusa.gif` | Imagens de abertura |

### Apêndice D — Glosário

- **Backdoor:** acesso alternativo intencional ou malicioso, normalmente disfarçado; no Metasploitable, há serviços propositais (ex.: 1524).
- **Brute force:** teste sistemático de credenciais; online (serviço) ou offline (hash).
- **Credential stuffing:** usar pares vazados em outros serviços, explorando reutilização.
- **DENY-SIGNAL:** texto na resposta que indica falha de autenticação; se ausente, o Medusa pode marcar acerto.
- **enum4linux:** ferramenta de enumeração SMB/Samba.
- **Federated identity:** delegação de autenticação a um IdP (SSO).
- **GET/POST:** métodos HTTP; GET coloca dados na URL, POST no corpo (e mais fácil de mascarar, mas não é segurança por si).
- **Hash:** saída de função de hash; usado em senhas e em quebra offline.
- **Hydra:** ferramenta de força bruta paralela; alternativa à Medusa.
- **MFA:** autenticação multifator; mais de um fator (conhecimento, posse, biometria).
- **Medusa:** auditoria de login paralela e modular.
- **Mangling rules:** regras de mutação de senhas (leet, números, maiúsculas).
- **NetBIOS:** serviço de resumo de nomes legado; TCP 139.
- **Nmap:** varredor de portas/serviços.
- **NTLM:** protocolo de autenticação da Microsoft (LM/NTLMv1/v2); sensível a captura/replay em contextos inadequados.
- **Pass-the-hash:** usar um hash NTLM como se fosse a senha; não é o foco aqui.
- **Password spraying:** uma senha contra muitos usuários.
- **Pentest:** teste de penetração autorizado.
- **PHPSESSID:** cookie de sessão PHP; segredo de sessão.
- **RC4/RC2:** cipher antigos; apareceram no banner SMTP SSLv2; fora do escopo.
- **RF:** *reconnaissance* / *footprinting* (reconhecimento).
- **Samba:** implementação SMB/Samba no Linux/Unix.
- **Session fixation:** forçar/adicionar um ID de sessão conhecido; mitigar com renovação no login.
- **SMB:** Server Message Block; compartilhamento e autenticação.
- **Spray:** ver *password spraying*.
- **SSH:** Secure Shell; sessão cifrada; chaves são preferíveis a senha.
- **SSLv2:** protocolo TLS antigo e inseguro; apareceu em banners; desativar.
- **Thread:** unidade de execução concorrente; `-t` no Medusa.
- **Token:** credencial/asserção curta (JWT, SAML, OAuth); precisa de validação e revogação.
- **Wordlist:** lista de candidatos (usuários/senhas) usada em ataque.
- **WAF:** *web application firewall*; pode limitar automatização, mas não substitui autenticação robusta.

### Apêndice E — Referências

- Medusa — documentação e manual: https://github.com/jmk-foofus/medusa e página do manual (`medusa(1)`).
- Nmap — documentação e `nmap(1)`: https://nmap.org/book/man.html.
- enum4linux — projeto/ferramenta (labs.portcullis.co.uk).
- Metasploitable 2 — SourceForge: https://sourceforge.net/projects/metasploitable/files/latest/download.
- Kali Linux — https://www.kali.org.
- OWASP — *Credential Stuffing*, *Authentication Cheat Sheet*, *OWASP Top 10* (2021), ASVS.
- NIST SP 800-63B — *Digital Identity Guidelines: Authentication and Lifecycle Management*.
- MITRE ATT&CK — T1110 (Brute Force), sub-técnicas T1110.001–.004.
- RFC 959/2577 (FTP), RFC 4013/2756/2831/2945 (SASL/NTLM/NTLMv2, conforme aplicável), RFC 4120 (Kerberos) — para leitura adicional.
- Samba/docs — configuração de shares, signing, `smbclient`.
- DVWA — Damn Vulnerable Web Application (projeto didático).

### Apêndice F — Como usar este relatório

- **Estudante:** leia os conceitos (seção 4), a metodologia (seção 5) e os comandos (apêndice A); repita em laboratório isolado.
- **Analista defensivo:** use os achados (seção 11) e as mitigações (seção 12) para montar controles e detecção.
- **Apresentador:** use a tabela de resultados (seção 10) e a comparação (9.4) como roteiro; mantenha as evidências anexas.
- **Auditor:** trate o documento como informação confidencial; masque credenciais em versões distribuídas; verifique escopo/autorização antes de qualquer repetição.

### Apêndice G — Correções e melhorias aplicadas

| Item | Antes | Depois / correção |
|---|---|---|
| Duplicação | “uma uma lista” | Removida |
| Ortografia | “Aataque”, “setença”, “computacionam”, “tantativas”, “poelos”, “vela”, “obrogatoriamente”, “mínino”, “CONSLUSÃO”, “prercisa”, “genrenciam” | Corrigidos |
| Hydra GPU | “utiliza a gpu” | Removido: Hydra não usa GPU; paralelismo é por processos/threads |
| Medusa protocolos | Lista com “rtp” e “telnet” duplicado | Lista ajustada aos módulos reais (`ftp`, `smbnt`, `web-form`, etc.) |
| Espaço de senha | “50 bilhões” para 6 caracteres com símbolos | Corrigido: ~56,8 bilhões (62) ou ~735 bilhões (95) |
| Permutação | Usada como sinônimo sem nuance | Explicada como força bruta pura com repetição |
| Password spraying | “impedir que o IP seja bloqueado” | Corrigido: foco em evitar bloqueio por conta; IP também importa |
| Sessão/federação | Misturados com “protocolos de autenticação” | Separados em mecanismos, estado e federação |
| “Crackeado” | Uso coloquial | “Recuperado por tentativa online”; diferença para quebra offline |
| Placeholders | “Nessa etapa…”, “Nessa fase…”, “Diante das vulnerabilidades…” | Substituídos por conteúdo técnico completo |
| Severidade | Tabela de achados ausente | Adicionada em 9.6 (F-01 a F-06), com escala, confiança e mitigação |
| IP | `.281` em algumas capturas | Padronizado `.201`, com nota de inconsistência |
| Extensões | `.1st` em algumas capturas | Padronizado `.lst`, com nota de tipografia/OCR |

---

## 15. Referências rápidas

- **Medusa:** `medusa -d` (lista de módulos), `medusa -M <modulo> -q` (opções do módulo), man page `medusa(1)`.
- **Nmap:** `nmap -sn` (host discovery), `-sV` (version detection), `-p` (ports).
- **enum4linux:** `enum4linux -a <alvo>` (tudo), `-u` (usuários), `-R` (RID cycling), conforme a versão.
- **Hydra:** `hydra -h` (opções), `http-post-form` (formulário).
- **SMB:** `smbclient -L //<alvo> -N` (listar shares anônimo), `smbclient //<alvo>/<share> -U 'DOMAIN\user'`.
- **DVWA:** `/dvwa/login.php`, `/dvwa/vulnerabilities/brute/`, níveis low/medium/high.

> **Encerramento:** este relatório é material de estudo e defesa. As credenciais e os comandos existem para provar viabilidade em ambiente isolado; devem ser usados apenas com autorização e responsabilidade.
