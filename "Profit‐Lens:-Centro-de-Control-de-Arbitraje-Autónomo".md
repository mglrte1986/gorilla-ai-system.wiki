<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Panel Profit-Lens | Rodamaster 86</title>
    <style>
        body { font-family: 'Segoe UI', sans-serif; background: #0f172a; color: white; margin: 0; padding: 20px; }
        .card { background: #1e293b; padding: 20px; border-radius: 12px; border: 1px solid #334155; margin-bottom: 20px; }
        .status-online { color: #22c55e; font-weight: bold; }
        h1 { color: #deff9a; }
    </style>
</head>
<body>
    <h1>Panel de Control Profit-Lens</h1>
    <div class="card">
        <h3>Estado del Sistema: <span class="status-online">ACTIVO (Protocolo GO86)</span></h3>
        <p>Monitorizando arbitrarios en tiempo real...</p>
    </div>
    
    <div class="card">
        <h3>Última Oportunidad Detectada</h3>
        <p id="data-feed">Esperando actualización del motor...</p>
    </div>

    <script>
        // Aquí conectaremos tu lógica de main.py mediante un archivo JSON o API
        console.log("Sistema GORILLA conectado.");
    </script>
</body>
</html>