# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Documentação do desafio prático da trilha **AWS Cibersegurança** (DIO), sobre ataques de força bruta de senhas usando **Kali Linux** e **Medusa**, contra ambientes vulneráveis de laboratório (**Metasploitable 2** e **DVWA**).

> Este repositório documenta os conceitos, comandos e raciocínio apresentados no curso, reproduzindo os cenários ensinados (FTP, formulário web do DVWA e SMB) e consolidando wordlists e recomendações de mitigação, conforme a cláusula de flexibilidade do próprio desafio.

## Ambiente de laboratório

Cenário proposto no curso: duas VMs no VirtualBox, em rede interna (*host-only*), isoladas da internet:

- **Kali Linux** – máquina atacante, com Medusa, Nmap, enum4linux e smbclient.
- **Metasploitable 2** – máquina alvo, propositalmente vulnerável, hospedando FTP, SMB e o **DVWA** (Damn Vulnerable Web Application).

A rede *host-only* garante que os testes fiquem isolados do restante da internet, evitando qualquer impacto fora do laboratório.

## Cenário 1 — Força bruta em FTP

Reconhecimento do serviço com Nmap para confirmar a porta 21 aberta e, em seguida, ataque de dicionário com Medusa:

```bash
nmap -p 21 192.168.56.102

medusa -h 192.168.56.102 -u msfadmin -P wordlists/senhas_comuns.txt -M ftp
```

- `-h` → host alvo
- `-u` → usuário único conhecido
- `-P` → wordlist de senhas
- `-M` → módulo do serviço (`ftp`)

## Cenário 2 — Ataque de força bruta em formulário web (DVWA)

O DVWA expõe um formulário de login HTTP que pode ser atacado com o módulo `web-form` do Medusa, informando os campos do formulário e a string que identifica falha de login:

```bash
medusa -h 192.168.56.102 -u admin -P wordlists/senhas_comuns.txt \
  -M web-form \
  -m FORM:"/dvwa/login.php" \
  -m DENY-SIGNAL:"login.php"
```

Esse cenário reforça por que aplicações web mal configuradas (sem *rate limiting* ou bloqueio por tentativas) são alvo fácil de automação de tentativas de login.

## Cenário 3 — Enumeração SMB e Password Spraying

Ataque encadeado, em duas etapas, simulando um ambiente corporativo mal configurado:

**1. Enumeração de usuários via SMB (RID cycling) com `enum4linux`:**

```bash
enum4linux -U 192.168.56.102
```

Esse comando lista usuários do domínio/workgroup (ex.: `msfadmin`, `root`, `postgres`, `service`, `ftp`, entre outros) e revela também a política de senhas (tamanho mínimo, ausência de bloqueio por tentativas), informação usada para planejar o ataque seguinte.

**2. Password spraying com Medusa**, usando a lista de usuários enumerada contra um pequeno conjunto de senhas comuns, evitando bloqueio de conta por tentar poucas senhas em muitos usuários (em vez de muitas senhas em um único usuário):

```bash
medusa -h 192.168.56.102 -U wordlists/usuarios.txt -P wordlists/senhas_comuns.txt -M smbnt -t 50
```

- `-U` → lista de usuários (gerada a partir da enumeração SMB)
- `-t` → threads paralelas

**3. Validação de acesso com `smbclient`**, confirmando que a credencial encontrada realmente abre as shares do alvo:

```bash
smbclient -L //192.168.56.102 -U msfadmin
```

## Limitações do Medusa (aula extra)

- É uma ferramenta de **tentativa e erro clássica**: eficaz como ponto de partida, mas não identifica padrões de comportamento do usuário nem se adapta dinamicamente.
- Soluções mais sofisticadas de defesa (e também de ataque) hoje recorrem a **automação e IA** para distinguir tráfego legítimo de tentativas maliciosas, o que o Medusa, isoladamente, não faz.
- É uma ferramenta **simples e acessível**, o que a torna ótima para aprendizado, mas insuficiente como única camada de auditoria em ambientes reais.

## Recomendações de mitigação

- **Políticas de senha fortes** e **bloqueio de conta após múltiplas tentativas** (lockout threshold).
- **Autenticação multifator (MFA)**, reduzindo o impacto de uma senha comprometida.
- **Rate limiting** em formulários web e serviços expostos (FTP, SMB).
- **Segmentação de rede**: serviços internos (como SMB e painéis administrativos) não deveriam ficar acessíveis por padrão a qualquer origem.
- **Monitoramento contínuo e auditorias regulares**, usando os próprios logs de autenticação para detectar varreduras e tentativas repetidas.
- **Desabilitar contas e serviços não utilizados** — muitos ambientes mantêm usuários e serviços legados ativos sem necessidade.

## Conclusões

- O Medusa é um ótimo ponto de partida para entender ataques de força bruta de forma prática, por ser uma abordagem clássica baseada em tentativa e erro.
- Ataques de força bruta não dependem de técnicas sofisticadas: o problema de entrada mais comum para um invasor costuma ser muito mais simples — um serviço exposto com senha fraca e sem monitoramento básico.
- Todo profissional de cibersegurança deve conhecer esse tipo de ataque e saber explicá-lo, inclusive para defesa (hoje, mesmo usuários leigos têm acesso a ferramentas automatizadas como essa).

## Recursos usados no curso

- [Kali Linux – Site Oficial](https://www.kali.org/)
- [DVWA – Damn Vulnerable Web Application](https://dvwa.co.uk/)
- [Medusa – Documentação](https://github.com/jmk-foofus/medusa)
- [Nmap – Manual Oficial](https://nmap.org/book/man.html)

---

Projeto da trilha **AWS Cibersegurança** — [DIO](https://www.dio.me/)
