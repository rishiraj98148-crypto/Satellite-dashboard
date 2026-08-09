# Satellite-dashboard
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">

<title>Ground Station Dashboard</title>

<style>

*{
    box-sizing:border-box;
}

body{
    margin:0;
    font-family:Arial,sans-serif;
    background:#020914;
    color:white;
}

header{
    background:#0b1b2d;
    padding:18px;
    display:flex;
    justify-content:space-between;
    align-items:center;
}

header h2{
    margin:0;
    color:#54ddff;
}

#status{
    padding:8px 14px;
    border-radius:20px;
    background:#123d29;
    color:#42ff91;
}

.container{
    padding:20px;
    max-width:900px;
    margin:auto;
}

.card{
    background:#0a1828;
    border:1px solid #23445e;
    border-radius:14px;
    padding:20px;
    margin-bottom:15px;
}

.card h3{
    margin-top:0;
    color:#59dfff;
}

.grid{
    display:grid;
    grid-template-columns:repeat(2,1fr);
    gap:12px;
}

.box{
    background:#06111d;
    padding:15px;
    border-radius:10px;
}

.value{
    font-size:22px;
    font-weight:bold;
    margin-top:5px;
}

button{
    width:100%;
    padding:13px;
    margin-top:10px;
    border:0;
    border-radius:8px;
    background:#148bc7;
    color:white;
    font-size:16px;
    font-weight:bold;
}

button:hover{
    background:#20a9ed;
}

#log{
    height:140px;
    overflow:auto;
    background:#020810;
    padding:10px;
    border-radius:8px;
    font-size:12px;
    color:#9de5ff;
}

@media(max-width:600px){

    .grid{
        grid-template-columns:1fr;
    }

}

</style>
</head>

<body>

<header>

    <h2>🛰️ Ground Station</h2>

    <div id="status">
        ● CONNECTED
    </div>

</header>


<div class="container">

    <!-- CONNECTION -->

    <div class="card">

        <h3>📡 Satellite Connection</h3>

        <div class="grid">

            <div class="box">
                Connection
                <div class="value" id="connection">
                    Connected
                </div>
            </div>

            <div class="box">
                Signal
                <div class="value" id="signal">
                    95%
                </div>
            </div>

            <div class="box">
                Latency
                <div class="value" id="latency">
                    42 ms
                </div>
            </div>

            <div class="box">
                Network
                <div class="value" id="network">
                    Online
                </div>
            </div>

        </div>

    </div>


    <!-- DATA -->

    <div class="card">

        <h3>📊 Network Data</h3>

        <div class="grid">

            <div class="box">
                Download
                <div class="value" id="download">
                    0 Mbps
                </div>
            </div>

            <div class="box">
                Upload
                <div class="value" id="upload">
                    0 Mbps
                </div>
            </div>

            <div class="box">
                Data Received
                <div class="value" id="rx">
                    0 MB
                </div>
            </div>

            <div class="box">
                Data Sent
                <div class="value" id="tx">
                    0 MB
                </div>
            </div>

        </div>

    </div>


    <!-- GPS -->

    <div class="card">

        <h3>📍 Ground Station Location</h3>

        <div class="grid">

            <div class="box">
                Latitude
                <div class="value" id="lat">
                    Waiting...
                </div>
            </div>

            <div class="box">
                Longitude
                <div class="value" id="lon">
                    Waiting...
                </div>
            </div>

        </div>

        <button onclick="getGPS()">
            📍 Get My GPS Location
        </button>

    </div>


    <!-- CONTROL -->

    <div class="card">

        <h3>⚙️ Connection Control</h3>

        <button onclick="checkConnection()">
            🔄 Check Satellite Connection
        </button>

        <button onclick="simulateLoss()">
            ⚠️ Test Reconnection
        </button>

    </div>


    <!-- LOG -->

    <div class="card">

        <h3>📜 System Log</h3>

        <div id="log">
            System initialized...<br>
            Ground station dashboard ready...
        </div>

    </div>

</div>


<script>

/* =========================================
   GROUND STATION DASHBOARD
   ========================================= */


/* LOG FUNCTION */

function addLog(message){

    const log =
        document.getElementById("log");

    const time =
        new Date().toLocaleTimeString();

    log.innerHTML +=
        "<br>[" +
        time +
        "] " +
        message;

    log.scrollTop =
        log.scrollHeight;
}


/* =========================================
   CHECK CONNECTION
   ========================================= */

function checkConnection(){

    addLog(
        "Checking satellite modem connection..."
    );


    /*
       REAL MODEM API GOES HERE.

       Example:

       fetch("http://192.168.1.1/api/status")
       .then(response => response.json())
       .then(data => {

           document.getElementById("signal")
              .innerText = data.signal + "%";

       });

       The exact URL depends on your
       authorized satellite modem.
    */


    setTimeout(()=>{

        document.getElementById("status")
            .innerText="● CONNECTED";

        document.getElementById("connection")
            .innerText="Connected";

        document.getElementById("network")
            .innerText="Online";

        addLog(
            "Satellite modem status checked."
        );

    },1000);
}


/* =========================================
   GPS
   ========================================= */

function getGPS(){

    if(!navigator.geolocation){

        addLog(
            "GPS is not supported."
        );

        return;
    }


    addLog(
        "Requesting device location..."
    );


    navigator.geolocation.getCurrentPosition(

        function(position){

            const lat =
                position.coords.latitude;

            const lon =
                position.coords.longitude;


            document.getElementById("lat")
                .innerText =
                lat.toFixed(6);


            document.getElementById("lon")
                .innerText =
                lon.toFixed(6);


            addLog(
                "GPS location received."
            );

        },

        function(){

            addLog(
                "Unable to obtain GPS location."
            );

        }

    );
}


/* =========================================
   SIMULATED CONNECTION LOSS
   ========================================= */

function simulateLoss(){

    const status =
        document.getElementById("status");

    const connection =
        document.getElementById("connection");

    const network =
        document.getElementById("network");


    status.innerText =
        "● CONNECTION LOST";

    status.style.background =
        "#481919";

    status.style.color =
        "#ff7777";


    connection.innerText =
        "Disconnected";

    network.innerText =
        "Offline";


    document.getElementById("signal")
        .innerText="0%";


    addLog(
        "⚠ Connection lost."
    );


    /* Automatic reconnect simulation */

    setTimeout(()=>{

        addLog(
            "Searching for satellite..."
        );


        let signal=0;


        const timer =
            setInterval(()=>{

                signal += 10;


                document.getElementById("signal")
                    .innerText =
                    signal+"%";


                if(signal>=100){

                    clearInterval(timer);


                    status.innerText =
                        "● CONNECTED";

                    status.style.background =
                        "#123d29";

                    status.style.color =
                        "#42ff91";


                    connection.innerText =
                        "Connected";

                    network.innerText =
                        "Online";


                    addLog(
                        "✅ Satellite connection restored."
                    );

                }

            },300);

    },1500);
}


/* =========================================
   DEMO NETWORK DATA
   ========================================= */

setInterval(()=>{

    const download =
        (10 + Math.random()*30)
        .toFixed(1);

    const upload =
        (2 + Math.random()*10)
        .toFixed(1);


    document.getElementById("download")
        .innerText =
        download+" Mbps";


    document.getElementById("upload")
        .innerText =
        upload+" Mbps";


},2000);


/* =========================================
   DEMO SIGNAL
   ========================================= */

setInterval(()=>{

    const status =
        document.getElementById("connection")
            .innerText;


    if(status==="Connected"){

        const signal =
            85 +
            Math.floor(Math.random()*16);


        const latency =
            30 +
            Math.floor(Math.random()*30);


        document.getElementById("signal")
            .innerText =
            signal+"%";


        document.getElementById("latency")
            .innerText =
            latency+" ms";

    }

},2500);


/* START */

addLog(
    "Dashboard started successfully."
);

addLog(
    "Waiting for authorized modem API..."
);

</script>

</body>
</html>
