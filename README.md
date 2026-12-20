# Estudo de segurança de senhas com Kali Linux e Medusa

## Sobre o projeto

Este repositório apresenta um estudo introdutório sobre riscos de autenticação por senha, inspirado no desafio **Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux**, do bootcamp Santander de Cibersegurança da DIO.

**Tipo de entrega:** estudo teórico e planejamento de laboratório. O objetivo é explicar os conceitos, os riscos e as principais medidas defensivas.

## Objetivos

- Compreender os conceitos de força bruta, password spraying e credential stuffing.
- Identificar o papel de Kali Linux, Medusa, VirtualBox, DVWA e Metasploitable 2 em um laboratório autorizado.
- Comparar riscos de autenticação em FTP, formulários web e SMB.
- Propor medidas para reduzir tentativas indevidas de acesso.

## Conceitos fundamentais

**Força bruta:** tentativa repetida de adivinhar uma credencial de acesso. Senhas curtas ou previsíveis são especialmente problemáticas.

**Password spraying:** uso de poucas senhas comuns em diferentes contas. Isso ressalta a importância de não usar senhas previsíveis e de monitorar padrões de login em várias contas.

**Credential stuffing:** tentativa de reutilizar credenciais anteriormente expostas. Uma senha única para cada serviço reduz esse risco.

## Ferramentas estudadas

| Ferramenta | Finalidade no aprendizado |

| VirtualBox | Executar máquinas virtuais em ambiente segregado. |
| Kali Linux | Ambiente Linux com ferramentas de avaliação de segurança. |
| Medusa | Ferramenta de testes de autenticação em laboratório permitido. |
| Metasploitable 2 | Máquina intencionalmente vulnerável para estudo. |
| DVWA | Aplicação web deliberadamente vulnerável para aprendizado. |

## Cenários para análise

### 1. Autenticação FTP

**Risco:** um serviço sem proteção suficiente pode sofrer tentativas repetidas de login com senhas fracas.

**Defesas:** desativar serviços desnecessários, evitar credenciais padrão, limitar tentativas de autenticação e analisar registros de acesso. Sempre que possível, preferir alternativas seguras ao FTP tradicional.

### 2. Formulários de login web (DVWA)

**Risco:** formulários sem controles apropriados podem permitir tentativas automatizadas de autenticação.

**Defesas:** autenticação multifator, limitação de requisições, monitoramento, políticas de senha e tratamento seguro das sessões.

### 3. Autenticação SMB

**Risco:** credenciais fracas e reutilizadas podem facilitar tentativas de acesso a diferentes contas e compartilhamentos.

**Defesas:** restringir acesso de rede, aplicar menor privilégio, acompanhar falhas de login e usar credenciais exclusivas e robustas.

## Planejamento de um laboratório autorizado

Uma atividade prática futura pode usar duas máquinas virtuais, uma com Kali Linux e outra com um sistema propositalmente vulnerável, conectadas **somente em uma rede isolada de laboratório**. O teste deve se limitar a contas e serviços próprios, com autorização explícita.

As etapas de testes, os registros coletados e os resultados só serão adicionados após a execução real. Nenhuma credencial real ou informação pessoal deve ser publicada no repositório.

## Medidas de prevenção recomendadas

1. Utilizar senhas longas, únicas e difíceis de prever.
2. Ativar autenticação multifator quando disponível.
3. Controlar e registrar tentativas de login anormais.
4. Atualizar sistemas e remover serviços desnecessários.
5. Aplicar o princípio do menor privilégio às contas.
6. Restringir serviços administrativos à rede necessária.

## Reflexão sobre o aprendizado

O estudo mostrou que a segurança não depende apenas de ferramentas técnicas: escolhas de configuração, políticas de senha e mecanismos de autenticação também são fundamentais. O uso de ferramentas de auditoria deve acontecer somente em ambientes autorizados. Documentar corretamente o que foi estudado e distinguir teoria de experimentação prática também faz parte de uma postura profissional responsável.

## Status da atividade

- [x] Pesquisa e organização dos conceitos
- [x] Análise de três tipos de cenário
- [x] Recomendações de prevenção
- [x] Instalação e preparação do Kali Linux para o laboratório
- [x] Execução de experimentos autorizados

## Referências

- [Desafio na DIO](https://web.dio.me/lab/criando-um-ataque-de-brute-force-de-senhas-com-medusa-e-kali-linux/learning/f43c7f6d-87fa-4f84-9471-a3dc3cc6fac7)
- [Kali Linux](https://www.kali.org/)
- [OWASP: Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [VirtualBox](https://www.virtualbox.org/)



