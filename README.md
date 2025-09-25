<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Organização dos Armários</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      display: flex;
      justify-content: center;
      align-items: flex-start;
      height: 100vh;
      background-color: #f4f4f4;
      gap: 30px;
      padding: 20px;
    }

    .grade {
      display: grid;
      grid-template-columns: 150px 150px;
      grid-template-rows: repeat(4, 100px);
      gap: 15px;
    }

    .armario {
      border: 2px solid #333;
      background-color: #fff;
      display: flex;
      justify-content: center;
      align-items: center;
      cursor: pointer;
      font-weight: bold;
      transition: background-color 0.3s;
    }

    .armario:hover {
      background-color: #d0ebff;
    }

    .painel {
      flex: 1;
      border: 2px solid #333;
      background-color: #fff;
      padding: 15px;
      max-height: 90vh;
      overflow-y: auto;
    }

    .painel h2 {
      margin-top: 0;
    }

    ul {
      padding-left: 20px;
    }
  </style>
</head>
<body>
  <!-- Grade dos armários -->
  <div class="grade">
    <div class="armario" onclick="mostrarItens('1L')">1L</div>
    <div class="armario" onclick="mostrarItens('1R')">1R</div>
    <div class="armario" onclick="mostrarItens('2L')">2L</div>
    <div class="armario" onclick="mostrarItens('2R')">2R</div>
    <div class="armario" onclick="mostrarItens('3L')">3L</div>
    <div class="armario" onclick="mostrarItens('3R')">3R</div>
    <div class="armario" onclick="mostrarItens('4L')">4L</div>
    <div class="armario" onclick="mostrarItens('4R')">4R</div>
  </div>

  <!-- Painel para mostrar os itens -->
  <div class="painel" id="painel">
    <h2>Clique em um armário</h2>
    <p>Os itens aparecerão aqui.</p>
  </div>

  <script>
    // Dados dos armários
    const itensArmarios = {
      "1L": [
        "3 bastões de cola quente",
        "2 placas de leds (16x16)",
        "1 cola branca",
        "1 prancheta",
        "Tintas (Azul, Branca, Verde e Amarelo)",
        "3 réguas (uma de 30 cm e duas Escalimetro Triangular)",
        "2 microfones K9 MIC",
        "Folhas A4",
        "2 paineis solares",
        "Envelopes plásticos A4",
        "Livro da Redhat",
        "Bexigas azuis e roxas",
        "1 borracha de apagar lápis",
        "2 pincéis",
        "1 rolinho de pintar parede",
        "2 tacos lixadores de EVA da Norton",
        "1 pote com parafusos e grampos"
      ],
      "1R": [
        "2 estiletes",
        "2 alicates de bico",
        "2 rolo de arame",
        "8 chaves allen",
        "1 pinça com garra",
        "1 câmera",
        "2 controles para projetor",
        "1 adaptador",
        "1 fita isolante",
        "1 HDTV",
        "6 mouses",
        "1 USB com adaptador de Internet",
        "1 alicate crimpador",
        "1 multímetro digital",
        "2 caixas de som",
        "Diversos conectores metálicos e parafusos",
        "1 trancadura de porta",
        "Vários fios de cobre",
        "1 pulseira antiestática",
        "Cabos dupont",
        "4 braçadeiras de cabo de alumínio",
        "2 conectores DB9",
        "1 cabo SATA",
        "1 mini mangueira de nível",
        "4 DVDs",
        "3 suportes de parede"
      ],
      "2L": [
        "2 fontes de alimentação HP PS-3381-1C2 de 400W",
        "1 notebook Sony VAIO",
        "1 netbook Acer Aspire One prateado",
        "4 discos rígidos (HD) SCSI Compaq MAN3735MC 72,8GB, 10.000 RPM",
        "1 HDD da marca Seagate",
        "1 ventoinha DC",
        "7 placas de redes antigas",
        "1 MAGNET PUMP PODEL PDD-20",
        "11 memórias RAM",
        "1 roteador Wi-Fi",
        "1 HD",
        "1 processador Intel Xeon quebrado",
        "1 dissipador de calor (cooler)",
        "1 fonte de alimentação 12V 2A bivolt",
        "1 base de carregamento Baofeng BF-888S",
        "1 drive de DVD",
        "21 HDs"
      ],
      "2R": [
        "7 Ruckus ZoneFlex 7363",
        "1 controle para projetor (na caixa branca)",
        "2 fontes de alimentação 12V",
        "1 cabo HDMI (na caixa branca)",
        "1 roteador D-Link Wireless ADSL2+, modelo DSL-G624T",
        "14 Pen Drives 4GB (na caixa marrom)",
        "1 pacote de etiqueta adesiva",
        "100 copos descartáveis",
        "3 eletrodos de pH",
        "1 Sensor de Nível de Líquido",
        "2 Sensores de Turbidez",
        "2 Sensores de nível de água com boia horizontal",
        "2 Módulos MPU-6050 (acelerômetro e giroscópio 3 eixos)",
        "1 módulo de fonte para protoboard MB102",
        "1 placa de driver de motor de passo ULN2003",
        "1 Módulo Sensor de pH com eletrodo (PH-4502c)",
        "1 DFPlayer Mini MP3 Player",
        "2 Módulos Sensor de Turbidez",
        "5 LEDs + PCB",
        "3 soquetes para bateria moeda CR2032",
        "1 cartão microSD Samsung",
        "1 tampa espelho para slot PCI Low Profile",
        "ABS cinza",
        "4 RAM + 1 SSD"
      ],
      "3L": [
        "1 fita de acabamento ric-rac",
        "Fitas vermelha, verde, rosa e amarela",
        "Folha de espuma de EVA (preta, vermelha, verde, amarela)",
        "1 cartolina",
        "2 cabos de energia tripolar universal",
        "1 cabo HDMI",
        "1 chapa de Teflon",
        "1 tecido não tecido (TNT)",
        "2 símbolos SPFC e um 43",
        "42 + 3 pacotes de talheres plásticos",
        "2 sacos de espetinho de bambu"
      ],
      "3R": [
        "2 fontes de alimentação",
        "1 BS laranja",
        "4 PLS vinho, vermelho, branco e azul",
        "1 fonte de alimentação Corsair VS450",
        "1 novelo de lã azul marinho",
        "1 estilete",
        "1 fita crepe",
        "1 dupla face",
        "34 bastões de cola quente",
        "1 carretel de linha multifilamento Power Pro",
        "1 sombrinha",
        "1 rolo de fio e dois pedaços",
        "2 rolos de fio bicolor paralelo",
        "7 cabos Ethernet",
        "2 rolos de filamento ABS Premium para impressão 3D"
      ],
      "4L": [
        "3 adaptadores HDMI para VGA (caixa marrom)",
        "Fios finos vermelho e azul",
        "3 retângulos de plástico",
        "3 adaptadores soldáveis com flange para caixa d'água (tamanhos diferentes)",
        "4 retentores de válvula FORTLEV (20 x 1/2)",
        "1 adaptador flange para caixa d'água soldável 50mm x 1.1/2",
        "Porca gaiola, parafusos, porcas"
      ],
      "4R": [
        "Sistema de Home Theater Samsung HT-E4500",
        "1 boca de som",
        "Bolsa preta",
        "2 caixas de projetor"
      ]
    };

    // Função que mostra os itens no painel
    function mostrarItens(armario) {
      const painel = document.getElementById("painel");
      painel.innerHTML = `<h2>Armário ${armario}</h2>`;

      if (itensArmarios[armario]) {
        const lista = document.createElement("ul");
        itensArmarios[armario].forEach(item => {
          const li = document.createElement("li");
          li.textContent = item;
          lista.appendChild(li);
        });
        painel.appendChild(lista);
      } else {
        painel.innerHTML += "<p>Sem itens cadastrados ainda.</p>";
      }
    }
  </script>
</body>
</html>
