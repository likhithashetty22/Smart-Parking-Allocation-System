<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Smart Parking Allocation System</title>

<style>
body{
    font-family: Arial, sans-serif;
    margin:0;
    background:#f4f6f9;
}

header{
    background:#2c3e50;
    color:white;
    text-align:center;
    padding:20px;
}

.container{
    width:90%;
    margin:auto;
    padding:20px;
}

.card{
    background:white;
    padding:20px;
    margin-bottom:20px;
    border-radius:10px;
    box-shadow:0 2px 8px rgba(0,0,0,0.1);
}

input{
    padding:10px;
    width:250px;
    margin-right:10px;
}

button{
    padding:10px 20px;
    border:none;
    cursor:pointer;
    border-radius:5px;
}

.allocate{
    background:#27ae60;
    color:white;
}

.exit{
    background:#e74c3c;
    color:white;
}

.slot-grid{
    display:grid;
    grid-template-columns:repeat(5,1fr);
    gap:15px;
}

.slot{
    text-align:center;
    padding:20px;
    border-radius:10px;
    color:white;
    font-weight:bold;
}

.available{
    background:#2ecc71;
}

.occupied{
    background:#e74c3c;
}

table{
    width:100%;
    border-collapse:collapse;
}

th,td{
    border:1px solid #ddd;
    padding:10px;
    text-align:center;
}

th{
    background:#34495e;
    color:white;
}

.stats{
    display:flex;
    gap:20px;
}

.stat-box{
    flex:1;
    background:#3498db;
    color:white;
    text-align:center;
    padding:20px;
    border-radius:10px;
}

h2{
    color:#2c3e50;
}
</style>
</head>

<body>

<header>
<h1>SMART PARKING ALLOCATION SYSTEM</h1>
<p>Nearest Slot Allocation • Entry/Exit Tracking • Slot Optimization</p>
</header>

<div class="container">

<div class="card">
<h2>Vehicle Entry</h2>

<input type="text" id="vehicleNo"
placeholder="Enter Vehicle Number">

<button class="allocate"
onclick="allocateSlot()">
Allocate Nearest Slot
</button>
</div>

<div class="card">
<h2>Parking Statistics</h2>

<div class="stats">

<div class="stat-box">
<h3 id="totalSlots">10</h3>
<p>Total Slots</p>
</div>

<div class="stat-box">
<h3 id="availableSlots">10</h3>
<p>Available</p>
</div>

<div class="stat-box">
<h3 id="occupiedSlots">0</h3>
<p>Occupied</p>
</div>

</div>
</div>

<div class="card">
<h2>Parking Slots</h2>
<div class="slot-grid" id="parkingGrid"></div>
</div>

<div class="card">
<h2>Vehicle Records</h2>

<table>

<thead>
<tr>
<th>Vehicle Number</th>
<th>Slot</th>
<th>Entry Time</th>
<th>Exit Time</th>
<th>Duration</th>
<th>Fee</th>
<th>Action</th>
</tr>
</thead>

<tbody id="vehicleTable"></tbody>

</table>
</div>

</div>

<script>

const slots = [];

for(let i=1;i<=10;i++)
{
    slots.push({
        id:i,
        occupied:false,
        vehicle:null
    });
}

const vehicles = [];

function updateSlots()
{
    const grid=document.getElementById("parkingGrid");
    grid.innerHTML="";

    slots.forEach(slot=>{

        let div=document.createElement("div");

        div.className=
        slot.occupied
        ?"slot occupied"
        :"slot available";

        div.innerHTML=
        "Slot "+slot.id+
        "<br>"+
        (slot.occupied?
        slot.vehicle:
        "Available");

        grid.appendChild(div);
    });

    document.getElementById("availableSlots")
    .innerText=
    slots.filter(s=>!s.occupied).length;

    document.getElementById("occupiedSlots")
    .innerText=
    slots.filter(s=>s.occupied).length;
}

function allocateSlot()
{
    const vehicleNo=
    document.getElementById("vehicleNo")
    .value.trim();

    if(vehicleNo==="")
    {
        alert("Enter Vehicle Number");
        return;
    }

    let nearestSlot=
    slots.find(slot=>!slot.occupied);

    if(!nearestSlot)
    {
        alert("Parking Full");
        return;
    }

    nearestSlot.occupied=true;
    nearestSlot.vehicle=vehicleNo;

    const vehicle={
        vehicleNo:vehicleNo,
        slot:nearestSlot.id,
        entry:new Date(),
        exit:null
    };

    vehicles.push(vehicle);

    document.getElementById("vehicleNo").value="";

    updateSlots();
    updateTable();

    alert(
    "Allocated Nearest Slot: "
    +nearestSlot.id
    );
}

function vehicleExit(index)
{
    vehicles[index].exit=
    new Date();

    let duration=
    ((vehicles[index].exit-
    vehicles[index].entry)
    /1000/60).toFixed(1);

    let fee=
    Math.max(20,
    Math.ceil(duration)*2);

    vehicles[index].duration=
    duration+" mins";

    vehicles[index].fee=
    "₹"+fee;

    let slotId=
    vehicles[index].slot;

    slots[slotId-1].occupied=false;
    slots[slotId-1].vehicle=null;

    updateSlots();
    updateTable();
}

function updateTable()
{
    const table=
    document.getElementById("vehicleTable");

    table.innerHTML="";

    vehicles.forEach((v,index)=>{

        let row=`
        <tr>
        <td>${v.vehicleNo}</td>
        <td>${v.slot}</td>
        <td>${v.entry.toLocaleTimeString()}</td>
        <td>${v.exit?
        v.exit.toLocaleTimeString()
        :'-'}</td>

        <td>${v.duration||'-'}</td>

        <td>${v.fee||'-'}</td>

        <td>
        ${
        v.exit?
        "Completed":
        `<button class="exit"
        onclick="vehicleExit(${index})">
        Exit
        </button>`
        }
        </td>

        </tr>
        `;

        table.innerHTML+=row;
    });
}

updateSlots();

</script>

</body>
</html>
