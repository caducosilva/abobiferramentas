![abobiferramentas](documentacao/imagens/capa.png)

# abobiferramentas

Mais de 25 ferramentas para o dia a dia de quem programa e de quem não programa, em um site só. Sem cadastro e sem anúncio.

### [Abrir o site](https://orbita-devtools.vercel.app)

| | |
| :-- | :-- |
| Onde roda | No navegador, no computador ou no celular |
| Feito com | React 19, TypeScript, Vite e Tailwind CSS |
| Licença | [MIT](LICENSE) |

![Tela inicial](documentacao/imagens/tela.png)

## Ferramentas

| Grupo | O que tem |
| :-- | :-- |
| Desenvolvimento | JSON, SQL, XML, conversor JSON, YAML e CSV, regex, JWT, UUID, Base64 e hashes, dados de teste, meta tags, comparador de textos |
| Geradores e validadores | CPF, CNPJ, senhas, QR Code, link de WhatsApp |
| Dinheiro e contas | Pix copia e cola, calculadoras, datas, unidades |
| Imagem | Compressor, conversor, remoção de dados da foto (EXIF), cores e contraste |
| Dia a dia | CEP, textos, currículo, notas com senha |
| Ônibus | Mogi das Cruzes, São Paulo, Fortaleza e cidades do Ceará |

Os documentos gerados são fictícios e servem só para testar sistemas.

## Privacidade

O que você digita é processado no próprio navegador. A exceção é a consulta de CEP, que envia o CEP digitado ao serviço público ViaCEP.

## Como funciona

```text
 você escolhe a ferramenta
        |
        v
 a página carrega só o código dela
        |
        v
 o cálculo acontece no navegador ----> favoritos e notas ficam no aparelho
```

## Rodar no seu computador

Precisa de [Node.js 20](https://nodejs.org/) ou mais novo.

```bash
git clone https://github.com/caducosilva/abobiferramentas.git
cd abobiferramentas
npm install
npm run dev
```

| Comando | Faz |
| :-- | :-- |
| `npm run build` | Gera o site e as páginas prontas em `dist/` |
| `npm run lint` | Confere os tipos |
| `npm run scrape:bus` | Atualiza os horários de Mogi das Cruzes |

## Histórico

| Versão | Data | Mudança |
| :-- | :-- | :-- |
| 2.2.0 | 26/12/2026 | Visual novo, tema escuro único e menu mais curto |

## Apoie

Se ajudou, um Pix é bem-vindo: `f74458dc-2a36-49bd-9250-1cef4365ebb8`

Feito por [Carlos Eduardo](https://github.com/caducosilva), sob licença [MIT](LICENSE).
