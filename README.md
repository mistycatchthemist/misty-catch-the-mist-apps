# misty-catch-the-mist-apps
Misty Restaurant Android Apps

function placeOrder(){
  let name = document.getElementById("customer").value.trim();
  let phone = document.getElementById("phone").value.trim();
  let address = document.getElementById("address").value.trim();

  if(!Object.keys(cart).length){
    alert("Please add food to cart");
    return;
  }

  if(!name || !phone || !address){
    alert("Please fill all details");
    return;
  }

  let summary = Object.keys(cart).map(i =>
    foods[i].name + " x " + cart[i] +
    " = ₹" + foods[i].price * cart[i]
  ).join("\n");

  let total = Object.keys(cart).reduce(
    (s,i) => s + foods[i].price * cart[i], 0
  );

  let message =
    "🍽️ MISTY CATCH THE MIST - NEW ORDER\n\n" +
    "Customer: " + name + "\n" +
    "Mobile: " + phone + "\n" +
    "Address: " + address + "\n\n" +
    "ORDER DETAILS:\n" + summary +
    "\n\nTotal: ₹" + total +
    "\n\nPlease confirm my order.";

  let whatsappURL =
    "https://wa.me/919315149132?text=" +
    encodeURIComponent(message);

  window.open(whatsappURL, "_blank");
}
