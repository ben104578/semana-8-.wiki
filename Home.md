Welcome to the semana-8- wiki!
<!DOCTYPE html>
<html lang="es">
         <head>
            <meta charset="UTF-8">
            <title>Dashboard con Bootsstrap</title>
            <link href="https://cdn.jsdelivr.net npm bootstrap5.3.3/dist/js/bootstrap.min.css"
            rel="styleshet">
            <style>
                body{  
                    font-family: Arial, Helvetica, sans-serif;
                    background-color: aquamarine;
                      margin: 0;
                      padding: 20px;  
                      display: flex;   
                }   
                *{
                    box-sizing: border-box;
                }     
                .sidebar{
                    width: 220px;
                    background-color: gold;
                    color: darkgray;
                    height: 100vh;
                    padding: 20px;
                    position: fixed;
                }
                .sidebar h2{
                    margin-top: 0;
                    text-align: center;
                }
                .sidebar ul{
                    list-style-type: none;
                    padding: 0;
                }
                .sidebar li{
                     padding: 10px 0;
                     border-bottom: 1px solid  rgb(52, 135, 11);
                }
                .sidebar ul li:hover{
                    background-color: aqua;
                    cursor: pointer;
                }
                .main-content{
                    margin-left:200px;
                    padding: 20px;
                    width: 100%;
                }
                  h1{
                    text-align: center;
                    color: blue;
                  }
                  .dashboard{
                    display: grid;
                    grid-template-columns:repeat(auto-fit,minmax(250px,1fr)); 
                    gap :20px;
                    margin-top: 30px;
                  }
                  .card{
                    background-color: aliceblue;
                    border-radius: 10px;
                    padding: 20px;  
                    box-shadow: 2px 2px 2px 1px rgba(73,38, 38,);
                    text-align: center;
                  }
                  .card h2{
                    margin: 10px 0;
                    color: aqua;
                  }
                  .card p{
                        font-size: 18px;
                        color: chocolate;
                   }
            </style>
         </head>
         <body>
            <div class="sidebar">
                <h2>Menú de opciones</h2>
              <ul>
                  <li>Inicio</li>
                  <li>Resumen</li>
                  <li>Préstamos</li>
                  <li>Salir</li>
              </ul>
            </div>
            <div class="main-content">
            <h1>Dashboard Financiero - Préstamos Bancario</h1>
            <div class="dashboard">
                <div class="card">
                    <h2>Cuota Inicial</h2>
                    <p>S/.32,550</p>
                </div>
                <div class="card">
                    <h2>Monto Financiero</h2>
                    <p>S/.122.450</p>
                </div>
                <div>
                    <div class="card">
                     <h2>Monto Financiero</h2>
                    <p>S/.3,302.47</p>
                   </div>
                </div>
            </div>
         </body>
</html>