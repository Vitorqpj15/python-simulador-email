# Sistema de E-mails em Python (POO)

Simulação simples de um sistema de e-mails feita em Python, utilizando Programação Orientada a Objetos (POO).

## Descrição

O projeto simula o envio, recebimento, leitura e exclusão de e-mails entre usuários, através de três classes principais: `Email`, `User` e `Inbox`.

## Classes

### `Email`
Representa um e-mail individual.

- **Atributos:** `sender` (remetente), `receiver` (destinatário), `subject` (assunto), `body` (corpo do e-mail), `timestamp` (data/hora de criação, gerada automaticamente com `datetime.datetime.now()`) e `read` (status de leitura, inicia como `False`).
- **Métodos:**
  - `mark_as_read()`: marca o e-mail como lido.
  - `display_full_email()`: marca o e-mail como lido e imprime todos os seus detalhes (remetente, destinatário, assunto, data/hora e corpo).
  - `__str__()`: define como o e-mail é exibido quando impresso (status de leitura, remetente, assunto e horário), usado na listagem de e-mails da inbox.

### `User`
Representa um usuário do sistema.

- **Atributos:** `name` (nome do usuário) e `inbox` (uma instância de `Inbox`, criada automaticamente).
- **Métodos:**
  - `send_email(receiver, subject, body)`: cria um `Email` e o entrega na inbox do destinatário.
  - `check_inbox()`: exibe a lista de e-mails da inbox do usuário.
  - `read_email(index)`: lê um e-mail específico da inbox pelo número.
  - `delete_email(index)`: apaga um e-mail específico da inbox pelo número.

### `Inbox`
Representa a caixa de entrada de um usuário.

- **Atributos:** `emails` (lista de objetos `Email`).
- **Métodos:**
  - `receive_email(email)`: adiciona um e-mail à lista.
  - `list_emails()`: lista todos os e-mails da inbox (ou avisa se estiver vazia).
  - `read_email(index)`: valida o índice informado e exibe o e-mail completo.
  - `delete_email(index)`: valida o índice informado e remove o e-mail da lista.

## Função `main()`

Cria dois usuários, `tory` (`User('Tory')`) e `ramy` (`User('Ramy')`), e demonstra o funcionamento do sistema:

1. `tory` envia um e-mail para `ramy`.
2. `ramy` envia um e-mail de resposta para `tory`.
3. `ramy` verifica sua inbox (`check_inbox()`).
4. `ramy` lê o primeiro e-mail (`read_email(1)`).
5. `ramy` apaga o primeiro e-mail (`delete_email(1)`).
6. `ramy` verifica a inbox novamente para confirmar a exclusão.

## Idiom `if __name__ == '__main__':`

O script usa o idiom padrão do Python para garantir que `main()` só seja executado quando o arquivo é rodado diretamente, e não quando é importado como módulo em outro script.

## Módulos utilizados

- `datetime`: usado para registrar a data e hora de criação de cada e-mail (`timestamp`).

## Como executar

```bash
python nome_do_arquivo.py
```