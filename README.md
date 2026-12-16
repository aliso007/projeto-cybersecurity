# Projeto de Auditoria de Segurança

Projeto prático desenvolvido com o objetivo de estudar técnicas de auditoria de segurança em ambientes controlados, utilizando Kali Linux, Metasploitable 2, DVWA e ferramentas de análise.

## Objetivos

- Compreender ataques de força bruta em ambientes de laboratório.
- Estudar enumeração de usuários e serviços SMB.
- Utilizar ferramentas de auditoria de segurança.
- Identificar vulnerabilidades e propor medidas de prevenção.
- Documentar procedimentos e resultados obtidos.

## Ambiente de Laboratório

| Componente | Utilização |
|---|---|
| Kali Linux | Sistema de auditoria |
| Metasploitable 2 | Máquina vulnerável |
| DVWA | Aplicação web vulnerável |
| VirtualBox | Virtualização |
| Host-only | Rede isolada de laboratório |

## Ferramentas utilizadas

- Medusa
- Enum4linux
- Kali Linux
- DVWA

## Atividades realizadas

### 1. Configuração do ambiente
Configuração das máquinas virtuais e comunicação em rede Host-only.

### 2. Enumeração SMB
Utilização do Enum4linux para identificar usuários e grupos disponíveis no serviço SMB do Metasploitable 2.

### 3. Testes com Medusa
Estudo de testes de autenticação utilizando FTP e HTTP, com listas fictícias de usuários e senhas.

### 4. Análise do DVWA
Configuração da aplicação DVWA no nível de segurança Low e análise do formulário de autenticação.

## Estrutura do projeto

```text
projeto-cybersecurity/
│
├── documentacao/
│   └── relatorio.md
│
├── evidencias/
│   ├── 01-kali-linux.png
│   ├── 02-metasploitable.png
│   ├── 03-enumeracao.png
│   ├── 04-dvwa-formulario.png
│   └── 05-verificacao-ambiente.png
│
├── resultados/
│   ├── enum4_output.txt
│   └── smb_users.txt
│
└── wordlists/
    ├── users.txt
    ├── pass.txt
    └── senhas_spray.txt
```

## Resultados

- Comunicação entre as máquinas virtuais confirmada.
- Serviço Apache identificado.
- Aplicação DVWA acessível.
- Usuários e grupos identificados por meio da enumeração SMB.
- Testes com Medusa realizados durante as atividades práticas, sem preservação do resultado detalhado.

## Medidas de prevenção

- Utilizar senhas fortes e exclusivas.
- Implementar autenticação multifator.
- Limitar tentativas de autenticação.
- Monitorar acessos suspeitos.
- Manter sistemas atualizados.
- Desativar serviços desnecessários.

## Considerações finais

O projeto proporcionou experiência prática com ferramentas de auditoria de segurança, permitindo compreender vulnerabilidades comuns e a importância de medidas preventivas.

**Observação:** todas as atividades foram desenvolvidas em ambiente de laboratório controlado, exclusivamente para fins educacionais.
