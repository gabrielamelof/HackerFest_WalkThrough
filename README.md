# 💻 HackerFest: 2019 - CTF Writeup

Writeup do laboratório **HackerFest: 2019** contendo o processo de exploração da máquina vulnerável.

O desafio envolve:

- Enumeração de rede
- Análise de aplicação web
- Exploração de vulnerabilidade em plugin WordPress
- Quebra de hash
- Acesso SSH
- Escalação de privilégios

---

# 📌 Informações da Máquina

| Item | Detalhe |
|-----|--------|
| Laboratório | HackerFest |
| Ano | 2019 |
| Tipo | Capture The Flag |
| Plataforma | Ambiente de laboratório |
| Foco | WordPress Exploitation |

---

# 📑 Índice

- [Reconhecimento](#-reconhecimento)
- [Enumeração Web](#-enumeração-web)
- [Descoberta de Plugins](#-descoberta-de-plugins)
- [Enumeração com WPScan](#-enumeração-com-wpscan)
- [Exploração com Metasploit](#-exploração-com-metasploit)
- [Quebra de Hash](#-quebra-de-hash)
- [Acesso SSH](#-acesso-ssh)
- [Escalação de Privilégios](#-escalação-de-privilégios)
- [Flags](#-flags)
- [Ferramentas Utilizadas](#-ferramentas-utilizadas)
- [Conclusão](#-conclusão)

---

# 🔎 Reconhecimento

Primeiro foi executado um **scan de rede com Nmap** para identificar hosts ativos.

```bash
nmap -sn <rede>
```
Após identificar o IP da máquina alvo, foi executado um scan completo de portas.


```bash
nmap -sC -sV <IP-alvo>
```

## Portas abertas encontradas
 ```bash
22/tcp open ssh
80/tcp open http
```

# 🛜 Enumeração Web
Com a porta 80 aberta, foi acessada a aplicação web através do navegador.

```bash
http://<IP-alvo>
```
Ao acessar a página, foi possível identificar que o site foi desenvolvido utilizando WordPress.

# 🔎 Descobeta de Plugins
Foi utilizada a ferramenta Wappalyzer para identificar tecnologias presentes na aplicação.

Ferramentas identificadas:

* WordPress

* Plugins instalados

# 🛠️ Enumeração com WPScan
Foi utilizada a ferramenta **WPScan** para identificar plugins vulneráveis.

```bash
wpscan --url http://<IP-alvo> --enumerate vp
```

Durante o scan foram encontradas vulnerabilidades em plugins do WordPress.

# 💣 Exploração com Metasploit
Após identificar as vulnerabilidades, foi utilizado o **Metasploit Framework** para explorar o plugin vulnerável.

A vulnerabilidade explorada foi uma SQL Injection presente em um plugin do Google Maps.

## Iniciando Metasploit
```bash
msfconsole
```
Selecionando o exploit apropriado.

Depois é necessário configurar o alvo.

```bash
set RHOSTS <IP-alvo>
```

Executando o exploit:

```bash
run
```

Após executar o exploit, foi possível obter um **hash de senha**.

# 🔓 Quebra de Hash 
O hash obtido foi salvo em um arquivo.

```bash
hash.txt
```

Em seguida foi utilizado o John the Ripper para quebrar o hash.

```bash
john hash.txt
```

Após o rocesso de crackimg, foi possível recuperar a **senha do usuário**.

# 🔐 Acesso SSH

Com as credenciais obtidas, foi possível acessar o sistema via SSH.

```bash
ssh webmaster@<IP-alvo> 
```

Após acessar o sistema, foi encontrad a flag do usuário.

# 🚀 Escalação de Privilégios 
Depois de obter acesso ao sistema, foi necessário realizar **privilégio escalation* para obter acesso ao usuário root. 

Como o usuário possuía permissões elevadas, foi possível alternar diretamente para root.

```bash
sudo su
```

Após isso, foi possível acessar o diretório do root e encontrar a flag final. 

# 🚩Flags 
## Flags do usuário 

```bash
83cad236438ff0c0dbce55d7f0034aee18f5c39e
```

## Flag do Root

```bash
3dcdf93d2976321d7a8c47a6bb2d48837d330624
```

# ⛏️ Ferramentas utilizadas
* Nmap;
* Wappalyzer;
* WPScan;
* Metasploit Framework;
* John the Ripper;
* SSH.

# 👍 Conclusão 
Esse laboratório mostra uma sequência clássica de exploração: 
1. Enumeração de rede;
2. Identificação de tecnologias web;
3. Enumeração de plugins vulneráveis;
4. Exploração de SQL Injection;
5. Quebra de hash;
6. Acesso ao sistema via SSH;
7. Escalação de privilégios.
