# practica2
Desarrollar una aplicación web interactiva utilizando JavaScript y jQuery
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Panel de Control Empresarial | Raphael</title>
    <link rel="stylesheet" href="estilos.css">
    <!-- Inclusión de jQuery mediante CDN -->
    <script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>
</head>
<body>

    <header class="encabezado">
        <div class="logo-titulo">
            <h1>Panel de Control Operativo</h1>
            <span class="subtitulo">Gestión de Ventas, Inventario y Desempeño</span>
        </div>
        <div class="controles-superiores">
            <button id="btn-notificaciones" class="btn-secundario">Avisos (2)</button>
            <button id="btn-tema" class="btn-primario">Modo Oscuro</button>
        </div>
    </header>

    <!-- Panel desplegable con slideToggle -->
    <section id="panel-notificaciones" class="caja-avisos" style="display: none;">
        <p><strong>Alerta de Inventario:</strong> Insumos de café y harina por debajo del 20%.</p>
        <p><strong>Meta Diaria:</strong> Ventas matutinas al 85% del objetivo proyectado.</p>
    </section>

    <main class="contenedor-principal">
        <!-- Navegación por pestañas -->
        <nav class="menu-vistas">
            <button class="tab-btn activa" data-vista="vista-resumen">Resumen General</button>
            <button class="tab-btn" data-vista="vista-inventario">Inventario y Ventas</button>
            <button class="tab-btn" data-vista="vista-empleados">Rendimiento de Personal</button>
        </nav>

        <!-- Barra de búsqueda y atajos de teclado -->
        <section class="barra-herramientas">
            <div class="buscador-grupo">
                <label for="buscador-tabla">Filtrar registros:</label>
                <input type="text" id="buscador-tabla" placeholder="Escribe producto o empleado...">
                <small id="contador-caracteres">0 caracteres</small>
            </div>
            <div class="atajos-info">
                <span>Atajo rápido: Presiona <strong>ESC</strong> para limpiar búsqueda.</span>
            </div>
        </section>

        <!-- VISTA 1: Resumen General y Gráficos Interactivos -->
        <section id="vista-resumen" class="seccion-vista">
            <div class="tarjetas-kpi">
                <div class="tarjeta" data-detalle="Incremento del 14% respecto a la semana anterior.">
                    <h3>Ventas Totales (Mes)</h3>
                    <p class="cifra">$48,500.00</p>
                    <span class="etiqueta-positiva">+14% vs mes anterior</span>
                </div>
                <div class="tarjeta" data-detalle="3 artículos requieren reabastecimiento inmediato.">
                    <h3>Nivel de Inventario</h3>
                    <p class="cifra">82%</p>
                    <span class="etiqueta-alerta">3 alertas activas</span>
                </div>
                <div class="tarjeta" data-detalle="Promedio basado en puntualidad y tiempos de entrega.">
                    <h3>Eficiencia Operativa</h3>
                    <p class="cifra">94.5%</p>
                    <span class="etiqueta-positiva">Óptimo</span>
                </div>
            </div>

            <!-- Caja dinámica para eventos de mouse (hover / click) -->
            <div id="visor-detalle" class="visor-detalle">
                Pasa el cursor o haz clic sobre una tarjeta o barra para ver el análisis detallado.
            </div>

            <!-- Gráfico de barras interactivo construido con HTML/CSS y controlado por jQuery -->
            <div class="contenedor-grafico">
                <h2>Ventas Semanales por Categoría</h2>
                <div class="grafico-barras">
                    <div class="barra-item" data-info="Desayunos Ejecutivos: $18,200 MXN (37.5% del total)">
                        <div class="barra" style="height: 85%;"><span>$18.2k</span></div>
                        <p>Desayunos</p>
                    </div>
                    <div class="barra-item" data-info="Cafetería y Bebidas: $14,800 MXN (30.5% del total)">
                        <div class="barra" style="height: 70%;"><span>$14.8k</span></div>
                        <p>Cafetería</p>
                    </div>
                    <div class="barra-item" data-info="Repostería y Postres: $9,500 MXN (19.6% del total)">
                        <div class="barra" style="height: 48%;"><span>$9.5k</span></div>
                        <p>Postres</p>
                    </div>
                    <div class="barra-item" data-info="Servicios Coffee Break: $6,000 MXN (12.4% del total)">
                        <div class="barra" style="height: 32%;"><span>$6.0k</span></div>
                        <p>Eventos</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- VISTA 2: Tabla de Inventario y Ventas -->
        <section id="vista-inventario" class="seccion-vista" style="display: none;">
            <h2>Control de Inventario y Rotación</h2>
            <div class="tabla-responsiva">
                <table id="tabla-datos">
                    <thead>
                        <tr>
                            <th>Código</th>
                            <th>Producto / Insumo</th>
                            <th>Categoría</th>
                            <th>Existencia</th>
                            <th>Ventas Semanales</th>
                            <th>Estado</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>PRD-01</td>
                            <td>Café en Grano Artesanal (1kg)</td>
                            <td>Cafetería</td>
                            <td>8 bolsas</td>
                            <td>42 unidades</td>
                            <td><span class="badge alerta">Reordenar</span></td>
                        </tr>
                        <tr>
                            <td>PRD-02</td>
                            <td>Paquete Desayuno Completo</td>
                            <td>Desayunos</td>
                            <td>45 raciones</td>
                            <td>120 unidades</td>
                            <td><span class="badge ok">Disponible</span></td>
                        </tr>
                        <tr>
                            <td>PRD-03</td>
                            <td>Panqué de Plátano Casero</td>
                            <td>Postres</td>
                            <td>18 piezas</td>
                            <td>65 unidades</td>
                            <td><span class="badge ok">Disponible</span></td>
                        </tr>
                        <tr>
                            <td>PRD-04</td>
                            <td>Insumos para Omelette</td>
                            <td>Desayunos</td>
                            <td>12 lotes</td>
                            <td>88 unidades</td>
                            <td><span class="badge alerta">Stock Bajo</span></td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </section>

        <!-- VISTA 3: Rendimiento de Empleados -->
        <section id="vista-empleados" class="seccion-vista" style="display: none;">
            <h2>Evaluación de Rendimiento del Personal</h2>
            <div class="tabla-responsiva">
                <table id="tabla-personal">
                    <thead>
                        <tr>
                            <th>Colaborador</th>
                            <th>Área</th>
                            <th>Órdenes Atendidas</th>
                            <th>Tiempo Promedio</th>
                            <th>Calificación</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>Ana Morales</td>
                            <td>Barra y Cafetería</td>
                            <td>145</td>
                            <td>4.2 min</td>
                            <td>9.8 / 10</td>
                        </tr>
                        <tr>
                            <td>Carlos Mendoza</td>
                            <td>Cocina</td>
                            <td>132</td>
                            <td>8.5 min</td>
                            <td>9.5 / 10</td>
                        </tr>
                        <tr>
                            <td>Sofía Ramírez</td>
                            <td>Atención a Clientes</td>
                            <td>160</td>
                            <td>3.1 min</td>
                            <td>9.9 / 10</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </section>
    </main>

    <footer class="pie-pagina">
        <p>Sistema de Monitoreo Empresarial © 2026 - Desarrollado con HTML5, CSS3, JS y jQuery</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>
