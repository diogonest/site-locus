# Locus Gestão Imobiliária — Website

Site institucional e catálogo de acomodações por temporada da **Locus Gestão Imobiliária** (Guarapari - ES), desenvolvido com design system Japandi (tons areia, terra e cacau), foco em usabilidade (Heurísticas de Jakob Nielsen), alta performance e padrão visual no nível de páginas de produto da Apple.

---

## 🏛️ Estrutura do Projeto

- **[`index.html`](index.html)** — Página principal institucional e de conversão:
  - Hero com proposta de valor e CTAs
  - **Quem Somos** (História, identidade, fundadores e valores)
  - **Nossa Expertise** (Gestão 360°, Performance de Receita, Suporte 24h, Padrão Hotelaria, Zelo Patrimonial, Transparência Total)
  - **Para Quem** (Proprietários & Hóspedes)
  - **Depoimentos** (Tabs com depoimentos de proprietários e hóspedes)
  - **Parceiros** (Programa exclusivo para corretores com repasse de leads quentes)
  - **A Experiência do Hóspede** (Showcase da coleção e diferenciais da estadia)
  - **Formulário do Proprietário** (Avaliação gratuita com validação e feedback acessível)
  - **Rodapé & WhatsApp Flutuante**

- **[`imoveis.html`](imoveis.html)** — Página dedicada à Coleção de Imóveis:
  - Hero com breadcrumb de navegação
  - Grid centralizado e responsivo de cards estilo Airbnb
  - Badges (*Superhost*, *Novo*, *Destaque*, *Coleção Privada*), fotos em alta definição, especificações, favoritos interativos e link direto para reserva no Airbnb
  - Seção de Diferenciais da Estadia e Card de Concierge via WhatsApp

- **[`styles.css`](styles.css)** — Design System base, tokens CSS, tipografia, navegação, heros e responsividade global.
- **[`sections.css`](sections.css)** — Estilos modulares de cada seção, cards, formulários e layouts da coleção.
- **[`main.js`](main.js)** — Lógica de interações (efeito scroll na nav, menu mobile, Intersection Observer reveal, tabs de depoimentos, validação de formulário).

---

## 🎨 Design System

- **Paleta Japandi:** Areia (`#faf8f5` a `#b5a07e`), Terra (`#8b7355` a `#5a4a33`), Cacau (`#4a3728` a `#1f1710`)
- **Tipografia:** `Amaranth` (Títulos e Display), `Hanken Grotesk` (Corpo e Leitura), `Montserrat` (Acentos e Rótulos)
- **Ícone Símbolo:** Chave estilizada em vetor minimalista

---

## 🚀 Como Executar Localmente

Você pode abrir os arquivos `.html` diretamente no navegador ou iniciar um servidor estático local:

```bash
# Com Python 3
python3 -m http.server 8080

# Ou com Node.js (npx)
npx serve .
```

Acesse em: `http://localhost:8080`
