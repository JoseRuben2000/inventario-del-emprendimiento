<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Inventario en Vivo - Zapatos, VS & Bath & Body</title>
  <style>
    :root {
      --primary: #b8326a;
      --dark: #222;
      --bg: #f8f9fa;
      --card: #ffffff;
    }
    * { box-sizing: border-box; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--dark);
      margin: 0;
      padding: 15px;
    }
    .container { max-width: 800px; margin: 0 auto; }
    h1 { font-size: 1.4rem; margin: 0 0 6px; text-align: center; color: var(--primary); }
    .estado-nube {
      text-align: center;
      font-size: 0.8rem;
      margin-bottom: 14px;
      color: #2e7d32;
      font-weight: 600;
    }

    /* Resumen superior */
    .resumen {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-bottom: 15px;
    }
    .stat {
      background: var(--card);
      padding: 12px;
      border-radius: 10px;
      text-align: center;
      box-shadow: 0 2px 5px rgba(0,0,0,0.05);
    }
    .stat span { display: block; font-size: 0.8rem; color: #666; }
    .stat strong { font-size: 1.2rem; color: var(--dark); }

    /* Formulario */
    form {
      background: var(--card);
      padding: 15px;
      border-radius: 10px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.05);
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-bottom: 15px;
    }
    .full { grid-column: span 2; }
    input, select, button {
      width: 100%;
      height: 44px;
      padding: 0 12px;
      font-size: 15px;
      border: 1px solid #ddd;
      border-radius: 8px;
    }
    button.btn-guardar {
      background: var(--primary);
      color: white;
      border: none;
      font-weight: bold;
      cursor: pointer;
    }
    button:disabled { opacity: 0.6; cursor: not-allowed; }

    /* Buscador y respaldo */
    .herramientas {
      display: flex;
      flex-direction: column;
      gap: 10px;
      margin-bottom: 15px;
    }
    .btn-sec {
      background: #333;
      color: white;
      border: none;
      font-size: 14px;
      cursor: pointer;
    }

    /* Lista de productos */
    .lista { display: flex; flex-direction: column; gap: 10px; }
    .item {
      background: var(--card);
      padding: 12px;
      border-radius: 10px;
      box-shadow: 0 2px 4px rgba(0,0,0,0.05);
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }
    .item-info { flex: 1; }
    .badge {
      display: inline-block;
      font-size: 0.72rem;
      padding: 2px 8px;
      border-radius: 12px;
      background: #fce4ec;
      color: var(--primary);
      font-weight: bold;
      margin-bottom: 4px;
    }
    .item-titulo { font-weight: bold; font-size: 1rem; }
    .item-detalle { font-size: 0.85rem; color: #555; margin: 2px 0; }
    .item-precio { font-size: 0.9rem; font-weight: 600; color: #2e7d32; }
    .agotado { color: #c62828; font-weight: bold; }

    .acciones { display: flex; align-items: center; gap: 6px; }
    .btn-mini {
      width: 38px;
      height: 38px;
      padding: 0;
      font-weight: bold;
      border: none;
      border-radius: 8px;
      cursor: pointer;
    }
    .btn-menos { background: #ff9800; color: white; }
    .btn-mas { background: #4caf50; color: white; }
    .btn-del { background: #e53935; color: white; }
  </style>
</head>
<body>
  <div class="container">
    <h1>Mi Inventario</h1>
    <div class="estado-nube" id="estadoNube">Conectando a la nube...</div>

    <div class="resumen">
      <div class="stat">
        <span>Unidades en stock</span>
        <strong id="totalUnidades">0</strong>
      </div>
      <div class="stat">
        <span>Valor total ($)</span>
        <strong id="valorTotal">$0.00</strong>
      </div>
    </div>

    <form id="formProducto">
      <select id="categoria" class="full" required>
        <option value="Zapatos">Zapatos</option>
        <option value="Victoria's Secret">Victoria's Secret</option>
        <option value="Bath & Body Works">Bath & Body Works</option>
        <option value="Otro">Otro</option>
      </select>
      <input type="text" id="nombre" class="full" placeholder="Producto (ej. Nike Air / Pure Seduction)" required>
      <input type="text" id="detalle" class="full" placeholder="Talla o Aroma/Tipo (ej. Talla 38 / Splash 250ml)" required>
      <input type="number" id="cantidad" placeholder="Cantidad" min="0" required>
      <input type="number" id="precio" placeholder="Precio ($)" step="0.01" min="0" required>
      <button type="submit" id="btnGuardar" class="btn-guardar full">Guardar en la Nube</button>
    </form>

    <div class="herramientas">
      <input type="text" id="buscador" placeholder="Buscar por nombre, talla, aroma o marca...">
      <button type="button" class="btn-sec" onclick="exportarJSON()">Descargar copia de seguridad (JSON)</button>
    </div>

    <div class="lista" id="listaInventario"></div>
  </div>

  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.0.2/firebase-app.js";
    import {
      getFirestore, collection, addDoc, updateDoc, deleteDoc,
      doc, onSnapshot, query, orderBy, serverTimestamp
    } from "https://www.gstatic.com/firebasejs/11.0.2/firebase-firestore.js";

    const firebaseConfig = {
      apiKey: "AIzaSyBPmIIetybaJsGWFPdH_tGigGYdaVKB148",
      authDomain: "inventario-emprendimiento.firebaseapp.com",
      projectId: "inventario-emprendimiento",
      storageBucket: "inventario-emprendimiento.firebasestorage.app",
      messagingSenderId: "417277624115",
      appId: "1:417277624115:web:fcf7abe38ef5a4ae2d4846",
      measurementId: "G-NYNRX15VJ7"
    };

    const app = initializeApp(firebaseConfig);
    const db = getFirestore(app);
    const productosRef = collection(db, "productos");

    let inventario = [];
    const form = document.getElementById('formProducto');
    const lista = document.getElementById('listaInventario');
    const buscador = document.getElementById('buscador');
    const estadoNube = document.getElementById('estadoNube');

    const q = query(productosRef, orderBy("creadoEn", "desc"));
    onSnapshot(q, (snapshot) => {
      inventario = snapshot.docs.map(d => ({ id: d.id, ...d.data() }));
      estadoNube.textContent = "● Sincronizado en tiempo real";
      estadoNube.style.color = "#2e7d32";
      renderizar();
    }, (error) => {
      console.error(error);
      estadoNube.textContent = "● Error de conexión (revisa Firestore o reglas)";
      estadoNube.style.color = "#c62828";
    });

    function renderizar() {
      const filtro = buscador.value.toLowerCase();
      lista.innerHTML = '';

      let unidades = 0;
      let valor = 0;

      inventario.forEach((item) => {
        unidades += item.cantidad;
        valor += item.cantidad * item.precio;

        const textoBusqueda = `${item.categoria} ${item.nombre} ${item.detalle}`.toLowerCase();
        if (!textoBusqueda.includes(filtro)) return;

        const stockTexto = item.cantidad === 0
          ? `<span class="agotado">AGOTADO (0)</span>`
          : `Stock: <strong>${item.cantidad}</strong>`;

        const div = document.createElement('div');
        div.className = 'item';
        div.innerHTML = `
          <div class="item-info">
            <span class="badge">${item.categoria}</span>
            <div class="item-titulo">${item.nombre}</div>
            <div class="item-detalle">${item.detalle}</div>
            <div class="item-precio">$${Number(item.precio).toFixed(2)} c/u · ${stockTexto}</div>
          </div>
          <div class="acciones">
            <button class="btn-mini btn-menos" title="Vender 1">-1</button>
            <button class="btn-mini btn-mas" title="Sumar 1">+1</button>
            <button class="btn-mini btn-del" title="Borrar">X</button>
          </div>
        `;

        div.querySelector('.btn-menos').onclick = () => cambiarStock(item.id, item.cantidad, -1);
        div.querySelector('.btn-mas').onclick = () => cambiarStock(item.id, item.cantidad, 1);
        div.querySelector('.btn-del').onclick = () => eliminar(item.id);

        lista.appendChild(div);
      });

      document.getElementById('totalUnidades').textContent = unidades;
      document.getElementById('valorTotal').textContent = `$${valor.toFixed(2)}`;
    }

    form.addEventListener('submit', async (e) => {
      e.preventDefault();
      const btn = document.getElementById('btnGuardar');
      btn.disabled = true;
      btn.textContent = "Guardando...";

      const categoria = document.getElementById('categoria').value;
      const nombre = document.getElementById('nombre').value.trim();
      const detalle = document.getElementById('detalle').value.trim();
      const cantidad = parseInt(document.getElementById('cantidad').value);
      const precio = parseFloat(document.getElementById('precio').value);

      try {
        const existente = inventario.find(p =>
          p.categoria === categoria &&
          p.nombre.toLowerCase() === nombre.toLowerCase() &&
          p.detalle.toLowerCase() === detalle.toLowerCase()
        );

        if (existente) {
          await updateDoc(doc(db, "productos", existente.id), {
            cantidad: existente.cantidad + cantidad,
            precio: precio
          });
        } else {
          await addDoc(productosRef, {
            categoria,
            nombre,
            detalle,
            cantidad,
            precio,
            creadoEn: serverTimestamp()
          });
        }
        form.reset();
      } catch (err) {
        alert("Error al guardar: " + err.message);
      } finally {
        btn.disabled = false;
        btn.textContent = "Guardar en la Nube";
      }
    });

    async function cambiarStock(id, cantidadActual, delta) {
      if (cantidadActual + delta < 0) return;
      await updateDoc(doc(db, "productos", id), {
        cantidad: cantidadActual + delta
      });
    }

    async function eliminar(id) {
      if (confirm('¿Eliminar este producto del inventario?')) {
        await deleteDoc(doc(db, "productos", id));
      }
    }

    buscador.addEventListener('input', renderizar);

    window.exportarJSON = () => {
      const blob = new Blob([JSON.stringify(inventario, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `respaldo_tienda_${new Date().toISOString().slice(0,10)}.json`;
      a.click();
    };
  </script>
</body>
</html>
