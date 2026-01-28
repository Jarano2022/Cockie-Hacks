const Nmejora = parseInt(window.prompt("ingrese el numero de mejora")) - 1;
const Nveces = parseInt(window.prompt("Ingrese numero de mejoras"));
let BucleHack1 = 0
while (BucleHack1 != Nveces) {Game.ObjectsById[Nmejora].amount++;BucleHack1++;}
