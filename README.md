# 🔐 Lab de Cibersegurança em Python: Simulação de Ransomware e Estratégias de Defesa

> Projeto desenvolvido como desafio prático da [DIO (Digital Innovation One)](https://www.dio.me/).  
> Objetivo: compreender, em ambiente 100% controlado e com arquivos fictícios, como ameaças como **Ransomware** e **Keylogger** operam — e como detectá-las, mitigá-las e proteger sistemas e usuários no mundo real.

⚠️ **Aviso legal e ético:** Este repositório tem finalidade **estritamente educacional**. Todos os experimentos descritos foram conduzidos em ambiente controlado e exclusivamente com arquivos fictícios. Utilizar técnicas semelhantes contra sistemas sem autorização expressa é crime (no Brasil, Lei nº 12.737/2012 — "Lei Carolina Dieckmann" — e Lei nº 14.155/2021).

---

## 📑 Sumário

- [Sobre o Projeto](#-sobre-o-projeto)
- [Estrutura do Repositório](#-estrutura-do-repositório)
- [Parte 1 — Ransomware Simulado](#-parte-1--ransomware-simulado-criptografia-e-descriptografia)
- [Parte 2 — Keylogger e Exfiltração de Dados](#-parte-2--keylogger-e-exfiltração-de-dados-estudo-conceitual)
- [Reflexão sobre Defesa, Detecção e Mitigação](#-reflexão-sobre-defesa-detecção-e-mitigação)
- [Principais Aprendizados](#-principais-aprendizados)
- [Referências Oficiais](#-referências-oficiais)

---

## 🎯 Sobre o Projeto

O objetivo deste projeto é compreender, na prática e de forma segura, como ameaças digitais como **Ransomware** e **Keylogger** operam — e, principalmente, como detectá-las, mitigá-las e proteger sistemas e usuários no mundo real.

### Decisão de Publicação Responsável

Por boas práticas de segurança da informação e uso responsável de código aberto:

- **Publicado:** simulação didática de criptografia e descriptografia simétrica (`cryptography.fernet`) restrita à pasta isolada `teste_files/`, acompanhada do script de restauração imediata.
- **Documentado apenas de forma conceitual (sem código):** os experimentos de **Keylogger** (captura de teclas e execução em segundo plano sem janela visível) e **exfiltração automática de dados por e-mail**, evitando disponibilizar código potencialmente abusivo em repositório público, scripts `.pyw` ou credenciais.

---

## 📂 Estrutura do Repositório

```text
simulacao-ransomware-defesa-python/
├── teste_files/
│   ├── senhas.txt                # Arquivo fictício de teste
│   └── dados_confidenciais.txt   # Arquivo fictício de teste
├── ransomware_simulado.py
├── descriptografar.py
└── README.md
```

---

## 🔒 Parte 1 — Ransomware Simulado (Criptografia e Descriptografia)

### Como funciona o fluxo

1. **Geração da chave:** o script cria uma chave simétrica com `Fernet.generate_key()` e a salva localmente em `chave.key`.
2. **Mapeamento restrito:** `os.walk()` percorre apenas a pasta `teste_files/`, ignorando os próprios scripts e arquivos `.key`.
3. **Criptografia:** lê o conteúdo binário de cada arquivo fictício e grava os bytes criptografados de volta.
4. **Mensagem simulada:** cria o arquivo `LEIA ISSO.txt` demonstrando como uma nota de resgate real costuma se apresentar.
5. **Restauração:** o script `descriptografar.py` lê a mesma chave `chave.key` e reverte o conteúdo dos arquivos com `decrypt()`.

### Como executar localmente (ambiente de teste)

**Pré-requisito:** Python 3.9 ou superior (exigido pelas versões atuais da biblioteca `cryptography`).

1. Clone o repositório:

   ```bash
   git clone [https://github.com/httpsdanii/simulacao-ransomware-defesa-python.git](https://github.com/httpsdanii/simulacao-ransomware-defesa-python.git)
   cd simulacao-ransomware-defesa-python
   ```

2. Instale a biblioteca `cryptography`:

   ```bash
   pip install cryptography
   ```

3. Certifique-se de que a pasta `teste_files/` contém apenas arquivos **fictícios** (por exemplo, `senhas.txt` e `dados_confidenciais.txt`).

4. Execute a simulação de criptografia:

   ```bash
   python ransomware_simulado.py
   ```

   Os arquivos dentro de `teste_files/` ficarão ilegíveis e os arquivos `chave.key` e `LEIA ISSO.txt` serão criados na raiz.

5. Execute a restauração:

   ```bash
   python descriptografar.py
   ```

   O conteúdo original dos arquivos fictícios será restaurado.

> 📌 **Dica de segurança nos testes:** se você já tiver executado o script de criptografia, rode `descriptografar.py` antes de testar novamente para evitar criptografar os arquivos duas vezes e perder a leitura original.

---

## 💻 Parte 2 — Keylogger e Exfiltração de Dados (Estudo Conceitual)

Durante as aulas e estudos em laboratório isolado, foi analisada a arquitetura básica de um **Keylogger** em três estágios:

1. **Captura de eventos do teclado:** bibliotecas de monitoramento de entrada (como `pynput`) registram eventos de pressionamento de tecla, diferenciando caracteres comuns (letras, números e símbolos) de teclas especiais (`Enter`, `Space`, `Tab`, `Backspace`, `Esc`), ignorando modificadores como `Shift`, `Ctrl` e `Alt`.
2. **Persistência e furtividade:** os registros são gravados sequencialmente em um arquivo de texto local (`.txt`). Em sistemas Windows, o uso da extensão `.pyw` (executada via `pythonw.exe`) permite rodar scripts sem abrir a janela do terminal — recurso legítimo do Python que, quando combinado a scripts de captura, evidencia por que usuários comuns muitas vezes não percebem processos suspeitos em execução.
3. **Exfiltração remota:** em cenários reais, atacantes enviam os dados coletados para fora da máquina periodicamente (por exemplo, via protocolo SMTP com bibliotecas como `smtplib` e `email.mime.text`, combinadas a temporizadores como `threading.Timer`). Em testes controlados de laboratório, nunca se utiliza a senha principal de uma conta — recorre-se à verificação em duas etapas e a **senhas de app** exclusivas, jamais versionadas no Git.

---

## 🛡️ Reflexão sobre Defesa, Detecção e Mitigação

Entender o funcionamento básico dessas ameaças reforça que a proteção depende de múltiplas camadas (**Defesa em Profundidade**):

| Camada de Defesa | Como ajuda contra Ransomware e Keylogger |
| --- | --- |
| **Antivírus / EDR** | Detecta assinaturas conhecidas e comportamentos anômalos, como criptografia em massa de arquivos ou criação de hooks de captura de teclado. |
| **Firewall e controle de saída** | Monitora e bloqueia conexões SMTP/externas inesperadas originadas por scripts desconhecidos, dificultando a exfiltração de dados. |
| **Sandboxing e isolamento** | Permite analisar arquivos ou scripts suspeitos em máquinas virtuais/ambientes isolados antes de executá-los no sistema principal. |
| **Backups (regra 3-2-1)** | Cópias offline/imutáveis são a principal garantia de recuperação contra ransomware sem depender de pagamento de resgate. |
| **Princípio do menor privilégio** | Impede que processos comuns modifiquem diretórios críticos do sistema ou instalem persistência automaticamente. |
| **Gestão de credenciais e MFA** | Autenticação em dois fatores reduz drasticamente o impacto caso uma senha seja vazada por um keylogger ou phishing. |
| **Conscientização do usuário** | Evita abrir anexos suspeitos, baixar executáveis piratas ou cair em engenharia social — a porta de entrada mais comum desse tipo de ataque. |

---

## 💡 Principais Aprendizados

- Como a criptografia simétrica (Fernet) pode ser tanto uma ferramenta essencial de proteção quanto um vetor de ataque quando mal utilizada.
- A importância de validar caminhos, tratar exceções e evitar expor chaves e credenciais em repositórios públicos.
- Como pequenas técnicas de execução em segundo plano aumentam a furtividade de malwares simples e exigem monitoramento ativo de processos e rede.
- O papel da documentação técnica responsável em portfólios de cibersegurança.

---

## 📚 Referências Oficiais

- [Python — Documentação Oficial](https://docs.python.org/3/)
- [Cryptography (Fernet)](https://cryptography.io/)
- [pynput — Biblioteca de Captura de Teclado](https://pypi.org/project/pynput/)
- [smtplib — Envio de E-mails com Python](https://docs.python.org/3/library/smtplib.html)
- [GitHub Markdown](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

---

## 👩‍💻 Autora

Desenvolvido por **Daniela Varela** — [GitHub (@httpsdanii)](https://github.com/httpsdanii)
