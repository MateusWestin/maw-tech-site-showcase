# Maw Tech — Site institucional

Site da **[Maw Tech](https://www.mawtech.com.br)**, consultoria de design e tecnologia. O site apresenta as quatro frentes da empresa (**design de produto, sites, software sob medida e dados**), mostra empresas e órgãos que já confiaram no trabalho e leva o visitante para uma conversa pelo WhatsApp ou para o formulário de contato.

> **Menos atrito. Mais resultado.** Sites que trazem clientes, sistemas sob medida para o seu processo e relatórios que orientam decisões, pensados a partir de quem vai usar.

![Home da Maw Tech](docs/screenshots/1-home.webp)

## Páginas

- **Home:** abertura animada, hero com vídeo e efeito de texto, faixa de rolagem, logos de clientes, serviços, sobre e chamada final.
- **Uma página por serviço**, todas geradas pelo mesmo componente (`ServicePage`) a partir de `src/data/services.ts`:
  - `/design`: Design de Produto e UX/UI
  - `/sites`: Sites Institucionais e Landing Pages
  - `/software-sob-medida`: Software Sob Medida
  - `/dados`: Relatórios Estratégicos

  Cada página tem "faz sentido para você se…", o que é entregue, as etapas do processo e chamada para contato.
- Botão flutuante de WhatsApp e formulário de contato.

| Página de serviço | Celular |
|---|---|
| ![Design de Produto](docs/screenshots/2-design.webp) | <img src="docs/screenshots/3-mobile.webp" width="300" alt="Home no celular"> |

## Stack

- **Astro** + TypeScript, site estático
- Animações em TypeScript puro (abertura, canvas do hero, faixa de rolagem)
- `public/contato.php`: recebe o formulário e envia por e-mail (hospedagem com PHP)
- `public/.htaccess`: regras do servidor Apache

---

> 🔒 **O código-fonte deste projeto é privado.** Este repositório é uma vitrine pública com a descrição e as telas do produto.
>
> Feito por **[Mateus Westin](https://github.com/MateusWestin)** · [Maw Tech](https://www.mawtech.com.br) · [mateuswestin.com](https://mateuswestin.com/)
