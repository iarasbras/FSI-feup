# Logbook 2 – FSI – Grupo 4 – Turno 13

**Iara Brás**
**Guilherme Sá**
**Henrique Vilarinho**

**CVE-2023-29809 — Cmaps v8.0 — Injeção SQL**

**Referência:**
[https://www.exploit-db.com/exploits/51422](https://www.exploit-db.com/exploits/51422)

---

## IDENTIFICAÇÃO

* Afeta o CompanyMaps (cmaps) webapp (php) versão 8.0 (testado em Windows, Mac e Linux).
* Injeção SQL no parâmetro **bookmap** do endpoint `rest/booking/index.php`.
* Entrada do utilizador não validada permite utilizar comandos SQL sobre a base de dados.
* Explorável remotamente via pedidos HTTP sem autenticação necessária.

---

## CATALOGAÇÃO

* Registada como CVE-2023-29809 no exploit.db por Lucas Loki.
* Divulgada em 27-04-2023 com prova de conceito pública.
* Entrada Exploit-DB contém a PoC e detalhes do parâmetro vulnerável.
* Gravidade varia com privilégios do utilizador de base de dados.

---

## EXPLOIT (SQL Injection)

* Valor de **bookmap** é concatenado numa query sem parametrização.
* Inserções maliciosas mudam a estrutura SQL, permitindo leituras ou alterações.
* Modo comum: error-based, union-based, ou blind SQLi, conforme resposta do servidor.
* Exploração facilmente automatizável com scripts que enviam requisições sequenciais.

---

## ATAQUES

* Extração de dados: emails, utilizadores, tokens de sessão.
* Possível takeover de contas se credenciais puderem ser lidas ou alteradas, na BD.
* Inserção de entradas falsas ou corrupção da integridade dos registos, pode ter custos elevados de restauro.
* Escalada de impacto se a conta de BD (não autenticada) tiver privilégios elevados.

---

## CORREÇÃO / CONTRAMEDIDAS

* Usar prepared statements / consultas parametrizadas; nunca concatenar inputs.
* Validar e normalizar **bookmap** com whitelist e limites de comprimento.
* Reduzir privilégios da conta de BD e aplicar autenticação ao endpoint.
* Após correção, testar com scanners em ambiente controlado e rever logs.
