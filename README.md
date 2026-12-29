# Simulação de Força Bruta e Password Spraying com Medusa

Projeto prático do desafio da DIO focado em auditoria defensiva, análise de vetores de autenticação (**FTP**, **formulário web/DVWA** e **SMB**) e mitigação em ambiente isolado.

> **Aviso ético:** Execução restrita a máquinas virtuais locais isoladas no VirtualBox (*Host-Only*), sem alvos externos ou autorização fora do laboratório.

## Topologia e Ambiente
- **Hipervisor:** VirtualBox (rede *Host-Only* isolada)
- **Origem:** Kali Linux
- **Alvos:** Metasploitable 2 e DVWA
- **Ferramentas:** Nmap, Medusa

## Estrutura do Repositório
- `wordlists/users.txt` — lista reduzida de usuários de teste
- `wordlists/passwords.txt` — lista curta para validação de comportamento
- `scripts/run-medusa-checks.sh` — automação da recolha com Nmap e Medusa (gera `logs/<timestamp>/` localmente, ignorado pelo `.gitignore`)
- `images/` — capturas de tela da rede, varredura e resultados

## Execução
```bash
chmod +x scripts/run-medusa-checks.sh
./scripts/run-medusa-checks.sh <IP_ALVO>
