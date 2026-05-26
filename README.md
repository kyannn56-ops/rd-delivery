import os

# Define o conteúdo do HTML combinando os três pilares do RD Delivery
html_content = """<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RD Delivery - Protótipo Inicial</title>
    <style>
        /* 1. VISUAL & DESIGN (Cores da logo musical: Preto, Vermelho e Branco) */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #121212;
            color: #ffffff;
            padding: 15px;
        }

        .container {
            max-width: 480px;
            margin: 0 auto;
            background: #1e1e1e;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 4px 15px rgba(0,0,0,0.5);
            border: 1px solid #333;
        }

        header {
            background-color: #ff0055; /* Vermelho vibrante para destacar */
            padding: 20px;
            text-align: center;
        }

        header h1 {
            font-size: 24px;
            font-weight: bold;
            letter-spacing: 1px;
        }

        header p {
            font-size: 14px;
            opacity: 0.9;
            margin-top: 5px;
        }

        .search-box {
            padding: 15px;
        }

        .search-box input {
            width: 100%;
            padding: 12px;
            border-radius: 25px;
            border: none;
            background: #2a2a2a;
            color: #fff;
            font-size: 14px;
        }

        .categories {
            display: flex;
            justify-content: space-around;
            padding: 10px 15px;
            background: #1a1a1a;
        }

        .category-item {
            text-align: center;
            font-size: 12px;
        }

        .category-icon {
            width: 50px;
            height: 50px;
            background: #ff0055;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            margin-bottom: 5px;
        }

        /* 3. ESTRUTURA DO CARDÁPIO (Código dos Produtos) */
        .menu-section {
            padding: 15px;
        }

        .section-title {
            font-size: 18px;
            margin-bottom: 15px;
            border-left: 4px solid #ff0055;
            padding-left: 8px;
        }

        .product-card {
            background: #2a2a2a;
            border-radius: 10px;
            padding: 12px;
            margin-bottom: 15px;
            border: 1px solid #383838;
        }

        .product-name {
            font-size: 16px;
            font-weight: bold;
            color: #ffffff;
        }

        .product-desc {
            font-size: 13px;
            color: #aaaaaa;
            margin: 5px 0 10px 0;
            line-height: 1.4;
        }

        .product-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .product-price {
            font-size: 16px;
            color: #00ff66;
            font-weight: bold;
        }

        .order-btn {
            background: #00ff66;
            color: #000000;
            padding: 8px 15px;
            border-radius: 20px;
            text-decoration: none;
            font-weight: bold;
            font-size: 13px;
        }

        /* 2. TEXTOS E COMUNICAÇÃO (Área de Copiar Roteiros internos) */
        .copy-panel {
            background: #1a1a1a;
            margin: 15px;
            padding: 15px;
            border-radius: 10px;
            border: 1px dashed #555;
        }

        .copy-panel h3 {
            font-size: 14px;
            color: #ff0055;
            margin-bottom: 10px;
        }

        .script-box {
            background: #111;
            padding: 10px;
            border-radius: 5px;
            font-size: 12px;
            color: #ccc;
            margin-bottom: 10px;
            white-space: pre-wrap;
        }
    </style>
</head>
<body>

    <div class="container">
        <header>
            <h1>RD DELIVERY 🍔</h1>
            <p>A comida do seu bairro, sem o preço do iFood!</p>
        </header>

        <div class="search-box">
            <input type="text" placeholder="O que você quer comer hoje?">
        </div>

        <div class="categories">
            <div class="category-item">
                <div class="category-icon">🍔</div>
                <span>Burguers</span>
            </div>
            <div class="category-item">
                <div class="category-icon">🍕</div>
                <span>Pizzas</span>
            </div>
            <div class="category-item">
                <div class="category-icon">🥤</div>
                <span>Bebidas</span>
            </div>
        </div>

        <div class="menu-section">
            <h2 class="section-title">Mais Vendidos na Região</h2>
            
            <div class="product-card">
                <div class="product-name">X-Burguer RD Especial</div>
                <div class="product-desc">Pão artesanal, blend bovino de 120g, muito queijo prato derretido e maionese da casa.</div>
                <div class="product-footer">
                    <span class="product-price">R$ 14,90</span>
                    <a href="#" class="order-btn">Pedir no WhatsApp</a>
                </div>
            </div>

            <div class="product-card">
                <div class="product-name">Pizza Brotinho Calabresa</div>
                <div class="product-desc">Massa caseira, molho de tomate natural, muçarela, calabresa defumada e orégano.</div>
                <div class="product-footer">
                    <span class="product-price">R$ 18,00</span>
                    <a href="#" class="order-btn">Pedir no WhatsApp</a>
                </div>
            </div>
        </div>

        <div class="copy-panel">
            <h3>📝 TEXTO 1: Mensagem para o Grupo de Clientes</h3>
            <div class="script-box">"Fala galera! Bem-vindos ao grupo do RD Delivery 🚀. Criamos esse espaço porque cansamos das taxas absurdas do iFood que deixam os lanches caros. Aqui você pede direto das lanchonetes do bairro com desconto real! Fiquem de olho nos cardápios abaixo."</div>

            <h3>📝 TEXTO 2: Abordagem para os Restaurantes</h3>
            <div class="script-box">"Olá, tudo bem? Sou o criador do RD Delivery. Percebi que o iFood cobra até 30% de taxa sobre os seus lanches. Quero colocar o seu cardápio no nosso sistema regional cobrando apenas uma taxa mínima por entrega fixa, permitindo que você venda mais barato e lucre mais. Topa testar com 3 lanches essa semana?"</div>
        </div>
    </div>

</body>
</html>
"""

# Salva o arquivo gerado
output_filename = "rd_delivery_prototipo.html"
with open(output_filename, "w", encoding="utf-8") as f:
    f.write(html_content)

print(f"Arquivo {output_filename} criado com sucesso.")
import os

# Define o conteúdo do HTML combinando os três pilares do RD Delivery
html_content = """<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RD Delivery - Protótipo Inicial</title>
    <style>
        /* 1. VISUAL & DESIGN (Cores da logo musical: Preto, Vermelho e Branco) */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #121212;
            color: #ffffff;
            padding: 15px;
        }

        .container {
            max-width: 480px;
            margin: 0 auto;
            background: #1e1e1e;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 4px 15px rgba(0,0,0,0.5);
            border: 1px solid #333;
        }

        header {
            background-color: #ff0055; /* Vermelho vibrante para destacar */
            padding: 20px;
            text-align: center;
        }

        header h1 {
            font-size: 24px;
            font-weight: bold;
            letter-spacing: 1px;
        }

        header p {
            font-size: 14px;
            opacity: 0.9;
            margin-top: 5px;
        }

        .search-box {
            padding: 15px;
        }

        .search-box input {
            width: 100%;
            padding: 12px;
            border-radius: 25px;
            border: none;
            background: #2a2a2a;
            color: #fff;
            font-size: 14px;
        }

        .categories {
            display: flex;
            justify-content: space-around;
            padding: 10px 15px;
            background: #1a1a1a;
        }

        .category-item {
            text-align: center;
            font-size: 12px;
        }

        .category-icon {
            width: 50px;
            height: 50px;
            background: #ff0055;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            margin-bottom: 5px;
        }

        /* 3. ESTRUTURA DO CARDÁPIO (Código dos Produtos) */
        .menu-section {
            padding: 15px;
        }

        .section-title {
            font-size: 18px;
            margin-bottom: 15px;
            border-left: 4px solid #ff0055;
            padding-left: 8px;
        }

        .product-card {
            background: #2a2a2a;
            border-radius: 10px;
            padding: 12px;
            margin-bottom: 15px;
            border: 1px solid #383838;
        }

        .product-name {
            font-size: 16px;
            font-weight: bold;
            color: #ffffff;
        }

        .product-desc {
            font-size: 13px;
            color: #aaaaaa;
            margin: 5px 0 10px 0;
            line-height: 1.4;
        }

        .product-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .product-price {
            font-size: 16px;
            color: #00ff66;
            font-weight: bold;
        }

        .order-btn {
            background: #00ff66;
            color: #000000;
            padding: 8px 15px;
            border-radius: 20px;
            text-decoration: none;
            font-weight: bold;
            font-size: 13px;
        }

        /* 2. TEXTOS E COMUNICAÇÃO (Área de Copiar Roteiros internos) */
        .copy-panel {
            background: #1a1a1a;
            margin: 15px;
            padding: 15px;
            border-radius: 10px;
            border: 1px dashed #555;
        }

        .copy-panel h3 {
            font-size: 14px;
            color: #ff0055;
            margin-bottom: 10px;
        }

        .script-box {
            background: #111;
            padding: 10px;
            border-radius: 5px;
            font-size: 12px;
            color: #ccc;
            margin-bottom: 10px;
            white-space: pre-wrap;
        }
    </style>
</head>
<body>

    <div class="container">
        <header>
            <h1>RD DELIVERY 🍔</h1>
            <p>A comida do seu bairro, sem o preço do iFood!</p>
        </header>

        <div class="search-box">
            <input type="text" placeholder="O que você quer comer hoje?">
        </div>

        <div class="categories">
            <div class="category-item">
                <div class="category-icon">🍔</div>
                <span>Burguers</span>
            </div>
            <div class="category-item">
                <div class="category-icon">🍕</div>
                <span>Pizzas</span>
            </div>
            <div class="category-item">
                <div class="category-icon">🥤</div>
                <span>Bebidas</span>
            </div>
        </div>

        <div class="menu-section">
            <h2 class="section-title">Mais Vendidos na Região</h2>
            
            <div class="product-card">
                <div class="product-name">X-Burguer RD Especial</div>
                <div class="product-desc">Pão artesanal, blend bovino de 120g, muito queijo prato derretido e maionese da casa.</div>
                <div class="product-footer">
                    <span class="product-price">R$ 14,90</span>
                    <a href="#" class="order-btn">Pedir no WhatsApp</a>
                </div>
            </div>

            <div class="product-card">
                <div class="product-name">Pizza Brotinho Calabresa</div>
                <div class="product-desc">Massa caseira, molho de tomate natural, muçarela, calabresa defumada e orégano.</div>
                <div class="product-footer">
                    <span class="product-price">R$ 18,00</span>
                    <a href="#" class="order-btn">Pedir no WhatsApp</a>
                </div>
            </div>
        </div>

        <div class="copy-panel">
            <h3>📝 TEXTO 1: Mensagem para o Grupo de Clientes</h3>
            <div class="script-box">"Fala galera! Bem-vindos ao grupo do RD Delivery 🚀. Criamos esse espaço porque cansamos das taxas absurdas do iFood que deixam os lanches caros. Aqui você pede direto das lanchonetes do bairro com desconto real! Fiquem de olho nos cardápios abaixo."</div>

            <h3>📝 TEXTO 2: Abordagem para os Restaurantes</h3>
            <div class="script-box">"Olá, tudo bem? Sou o criador do RD Delivery. Percebi que o iFood cobra até 30% de taxa sobre os seus lanches. Quero colocar o seu cardápio no nosso sistema regional cobrando apenas uma taxa mínima por entrega fixa, permitindo que você venda mais barato e lucre mais. Topa testar com 3 lanches essa semana?"</div>
        </div>
    </div>

</body>
</html>
"""

# Salva o arquivo gerado
output_filename = "rd_delivery_prototipo.html"
with open(output_filename, "w", encoding="utf-8") as f:
    f.write(html_content)

print(f"Arquivo {output_filename} criado com sucesso.")

