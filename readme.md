# Projeto QR Code

Aplicação em Node.js para gerar QR Codes no terminal e criar senhas aleatórias.

## Funcionalidades

- Geração de QR Code a partir de um link informado pelo usuário.
- Opção de exibir o QR Code em formato normal ou compacto no terminal.
- Geração de senhas aleatórias com tamanho configurável.

## Requisitos

- Node.js 20 ou superior.
- npm.

## Instalação

```bash
npm install
```

## Configuração

O projeto lê variáveis de ambiente do arquivo `.env`.

Exemplo:

```env
PASSWORD_LENGTH=12
```

## Como executar

```bash
npm start
```

Depois de iniciar, o programa mostra um menu no terminal com duas opções:

1. Gerar QR Code
2. Gerar senha

### Gerar QR Code

1. Escolha a opção de QR Code.
2. Informe o link.
3. Escolha o tipo de saída:
	 - `1` para QR Code normal.
	 - `2` para QR Code compacto no terminal.

### Gerar senha

1. Escolha a opção de senha.
2. O sistema gera uma senha aleatória usando o tamanho definido em `PASSWORD_LENGTH`.

## Estrutura do projeto

```text
src/
	index.js
	prompts-schema/
		prompt-schema-main.js
		prompt-schema-qrcode.js
	services/
		password/
			create.js
			handle.js
			utils/
				permitted-characters.js
		qr-code/
			create.js
			handle.js
```

## Dependências

- `chalk`
- `prompt`
- `qrcode-terminal`

## Observação

Se o QR Code não aparecer no terminal, verifique se o link foi informado corretamente e se a execução está acontecendo em um terminal compatível com saída ASCII.
