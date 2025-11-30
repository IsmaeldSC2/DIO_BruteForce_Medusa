# DIO_BruteForce_Medusa
Auditoria de segurança em ambiente controlado (Kali/Metasploitable 2) com a ferramenta Medusa. Projeto simula ataques de Força Bruta e Password Spraying contra serviços FTP, DVWA (Web) e SMB. Demonstração prática de vulnerabilidades de autenticação e propostas de mitigação.
# 🛡️ Projeto de Auditoria de Segurança: Ataques de Força Bruta com Medusa

## Desafio DIO: Implementação, Documentação e Mitigação de Força Bruta

Este projeto documenta a simulação de ataques de força bruta contra serviços comuns (FTP, Web - DVWA, e SMB) em um ambiente controlado (Kali Linux e Metasploitable 2), utilizando a ferramenta **Medusa**. O objetivo é exercitar o uso de ferramentas de auditoria e propor medidas de segurança efetivas para as vulnerabilidades encontradas.

---

### ⚙️ 1. Configuração do Ambiente e Reconhecimento

O ambiente foi configurado com duas Máquinas Virtuais (VMs) na rede **Host-Only** (Interna).

| Componente | Função | Endereço IP |
| :--- | :--- | :--- |
| **Atacante** | Kali Linux | (Seu IP do Kali) |
| **Alvo Vulnerável** | Metasploitable 2 | `192.168.56.101` |

#### **Reconhecimento de Serviços (Nmap)**

O `Nmap` foi utilizado para confirmar que os serviços essenciais (FTP, HTTP e SMB/Samba) estavam ativos no alvo, indicando as portas 21, 80, 139 e 445 abertas.

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.101
```
<img width="697" height="590" alt="Captura de tela 2025-11-28 111603" src="https://github.com/user-attachments/assets/e9330c27-311e-4337-8451-7330e5205b22" />

🔓 2. Cenários de Ataque de Força Bruta com Medusa
Três cenários foram explorados usando a ferramenta Medusa para validar a fraqueza nas credenciais do Metasploitable.

A. Ataque 1: Força Bruta em Formulário Web (DVWA)
O ataque explorou a falta de Rate Limiting no formulário de login do DVWA, permitindo múltiplas tentativas.

| Componente | Função | Endereço IP |
| :--- | :--- | :--- |
| **Atacante** | Kali Linux | (Seu IP do Kali) |
| **Alvo Vulnerável** | Metasploitable 2 | 192.168.56.101 |

Evidência de Sucesso: Múltiplas combinações de credenciais válidas foram descobertas.
<img width="1919" height="1079" alt="Captura de tela 2025-11-29 095624" src="https://github.com/user-attachments/assets/7acc9cdd-0582-45fa-a2e1-fd462c4c3024" />

B. Ataque 2: Password Spraying em Serviço SMB (Samba)
A técnica de Password Spraying testou senhas comuns (senhas_spray.txt) contra uma lista de usuários (smb_users.txt) no serviço SMB, evitando o bloqueio de contas.
#### **B. Ataque 2: Password Spraying em Serviço SMB (Samba)**

| Ação | Comando Utilizado |
| :--- | :--- |
| **Criação de Usuários SMB** | `echo -e "user\nmsfadmin\nservice" > smb_users.txt` |
| **Criação de Senhas Spray** | `echo -e "password\n123456\nWelcome123" > senhas_spray.txt` |
| **Comando Medusa (SMB)** | `medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50` |

Validação e Enumeração de Compartilhamentos: Com a credencial obtida, foi possível listar os compartilhamentos SMB no alvo.

```Bash
smbclient -L //192.168.56.101 -U msfadmin
```
<img width="847" height="445" alt="Captura de tela 2025-11-30 010207" src="https://github.com/user-attachments/assets/49e46ad3-ce21-4ddb-aaba-6973e8e13f8f" />

### 🛡️ 3. Recomendações de Mitigação (Prevenção)

Para proteger os serviços contra os ataques de força bruta simulados, as seguintes medidas devem ser implementadas:

1.  **Bloqueio de Tentativas (Rate Limiting):** Implementar bloqueio temporário por IP após 5 tentativas falhas de login (essencial para o serviço Web/DVWA).
2.  **Políticas de Senha Robustas:** Exigir senhas com no mínimo **12 caracteres** e alta complexidade, para inviabilizar ataques de dicionário.
3.  **Autenticação Multifator (MFA):** Usar MFA em todas as contas administrativas.
4.  **Hardenização de Serviços:**
    * Desativar serviços legados, como o **FTP e SMB**, se não forem estritamente necessários.
    * Mudar nomes de usuários padrões (`admin`, `msfadmin`, `root`).

---

### 💡 Conclusão

O projeto demonstrou que a ausência de políticas de autenticação e de bloqueio de tentativas torna os serviços vulneráveis a ataques automatizados de força bruta. O uso de ferramentas como o Medusa é fundamental na fase de auditoria para identificar e corrigir estas falhas.
