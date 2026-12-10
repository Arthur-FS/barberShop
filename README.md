# Barber Shop — Site para Barbearia (Demonstração)

Site pronto para barbearia, em HTML e CSS puro, com agendamento pelo WhatsApp. É uma **demonstração vendável**: os dados são de exemplo e são trocados pelos dados reais de cada cliente.

> ⚠️ **Demonstração — dados de exemplo.** Nome, telefone, endereço, e-mail, serviços e preços desta página são exemplos. Nada aqui é uma barbearia real.

## O que o site tem

- Página inicial com slogan, foto e botão **Agendar pelo WhatsApp**
- Horários de funcionamento (seg. a sex. 9h–19h, sábado 9h–14h, domingo fechado)
- Sobre a barbearia, com texto real (sem "Lorem ipsum")
- Serviços com preço: Corte Social R$ 35, Corte Degradê R$ 40, Barba R$ 25, Corte + Barba R$ 55, Sobrancelha R$ 15 — valores de exemplo
- Agendamento: o cliente preenche nome, serviço, data e mensagem, e o site abre o WhatsApp da barbearia com a mensagem pronta. Sem backend, sem cadastro, sem mensalidade de sistema
- Galeria de fotos (fotos de exemplo na pasta `images/`)
- Localização com endereço de exemplo em Marília-SP e mapa do Google Maps

## Para quem serve

Donos de barbearia que hoje só têm Instagram ou só atendem por WhatsApp e querem uma página profissional para mostrar serviços, preços e horários — e receber agendamento organizado.

## Como personalizar para um cliente

Tudo está marcado com comentários `TROCAR` no `index.html`. É só buscar por cada item:

| O que trocar | Onde |
|---|---|
| Número do WhatsApp | `index.html` — procure por `5514999999999` (são 3 lugares: botão do banner, comentário no topo e o script de agendamento no final). Troque pelo número real: código do país + DDD + número, só dígitos. Ex.: (14) 98765-4321 vira `5514987654321` |
| Endereço | `index.html` — procure por `Rua Exemplo` (seção Sobre e seção Localização) |
| Mapa | `index.html` — seção `#location`, no `iframe`. Gere o mapa do endereço real em Google Maps > Compartilhar > Incorporar um mapa |
| Serviços e preços | `index.html` — seção `#services` (caixas e tabela de preços) e as opções do formulário de agendamento |
| Fotos | Pasta `images/` — troque as fotos de exemplo pelas fotos reais, mantendo os mesmos nomes de arquivo |
| Nome e e-mail | `index.html` — procure por `Barber Shop` e `contato@barbershop-exemplo.com.br` |
| Cores | `css/style.css` — no topo, em `:root`: `--color-primary` e `--color-secundary` |

## Como rodar

Não precisa de build nem de servidor de aplicação. Basta abrir o `index.html` no navegador, ou servir a pasta com um servidor estático:

```bash
python3 -m http.server 8000
```

Depois abra http://localhost:8000 no navegador.

Para publicar, basta hospedar os arquivos em qualquer hospedagem estática (ex.: GitHub Pages, Netlify ou Vercel).

## Modelo de venda sugerido

Sugestão de exemplo — o Arthur define os valores finais com cada cliente, não é promessa de preço:

- **Criação do site (uma vez):** personalização completa — nome, telefone, endereço, serviços, preços, fotos e mapa — e publicação.
- **Mensalidade de manutenção:** troca de fotos, preços e horários, pequenos ajustes de texto e suporte. É a mensalidade que mantém a renda todo mês, não a venda única.

O arquivo `PROPOSTA.md` tem um texto pronto para mandar para um dono de barbearia no WhatsApp.

## Tecnologias

- HTML e CSS puro, fonte Poppins (Google Fonts)
- JavaScript puro só no agendamento (monta a mensagem do WhatsApp)
- Sem backend, sem banco de dados, sem bibliotecas externas

## Autor

Arthur Felipe da Silva Santos — https://github.com/Arthur-FS
