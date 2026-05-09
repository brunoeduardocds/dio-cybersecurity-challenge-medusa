# Desafio DIO - Segurança Ofensiva com Kali Linux e Medusa

## 📝 Descrição do Projeto
Este projeto consiste na simulação de auditorias de segurança e ataques de força bruta em um ambiente controlado. O objetivo é compreender como ferramentas de exploração funcionam para, a partir disso, implementar medidas de mitigação e fortalecer a postura de segurança de sistemas e redes.

## 🛠️ Tecnologias e Ferramentas
- **Sistema Operacional:** Kali Linux (Distribuição voltada para Pentest).
- **Alvo da Simulação:** Metasploitable 2 (VM propositalmente vulnerável).
- **Ferramenta de Ataque:** Medusa (Brute Force modular e veloz).
- **Serviços Auditados:** FTP, SMB e Formulários Web (HTTP).

## 🌐 Arquitetura do Ambiente
Para garantir a segurança, as máquinas foram configuradas em uma rede isolada (Host-Only) no VirtualBox:
- **Atacante (Kali):** 192.168.56.10
- **Alvo (Metasploitable):** 192.168.56.20

---

## 🚀 Cenários de Teste

### 1. Ataque de Força Bruta em FTP
Neste cenário, simulamos o acesso ao serviço de transferência de arquivos utilizando uma wordlist personalizada.
- **Comando:** `medusa -h 192.168.56.20 -u msfadmin -P wordlist.txt -M ftp`
- **Resultado Esperado:** O Medusa identifica a credencial correta (`msfadmin:msfadmin`) e encerra o processo com a mensagem `SUCCESS`.

### 2. Password Spraying em SMB
Diferente da força bruta comum, aqui testamos uma única senha contra uma lista de múltiplos usuários para evitar o bloqueio de contas.
- **Comando:** `medusa -h 192.168.56.20 -U usuarios.txt -p senha123 -M smbnt`
- **Contexto:** Simula um cenário corporativo onde usuários costumam utilizar senhas fracas ou padronizadas (ex: `Empresa2024`).

### 3. Automação em Formulário Web (DVWA)
Auditoria no sistema DVWA hospedado no alvo, simulando uma tentativa de login administrativo.
- **Comando:** `medusa -h 192.168.56.20 -u admin -P wordlist.txt -M http -m DIR:/dvwa/login.php`

---

## 🛡️ Medidas de Mitigação e Prevenção
Para cada ataque simulado, as seguintes defesas são recomendadas:

1. **Políticas de Senhas Fortes:** Implementar exigência de caracteres especiais, números e letras maiúsculas/minúsculas.
2. **Bloqueio de IP (Rate Limiting):** Utilizar ferramentas como o **Fail2Ban** para bloquear IPs que realizam múltiplas tentativas de login falhas.
3. **Autenticação de Dois Fatores (2FA):** Essencial para proteger serviços críticos como FTP e Logins Web, invalidando ataques baseados apenas em senhas.
4. **Desativação de Serviços Desnecessários:** Manter portas como FTP fechadas se não houver necessidade real de uso.

## 🎓 Conclusão
A prática demonstrou a eficácia de ataques automatizados contra serviços mal configurados e a importância vital de camadas extras de segurança. A documentação destes processos é o primeiro passo para uma gestão de vulnerabilidades eficiente.# dio-cybersecurity-challenge-medusa
Desafio do curso de Cybersecurity da Dio me
