aller a l'id precedent: 

url = window.location.href;
var regex = new RegExp("[?&]" + 'id_order' + "(=([^&#]*)|&|#|$)");
results = regex.exec(url);
id_order = decodeURIComponent(results[2].replace(/\+/g, " "));

new_url = url.replace('id_order=' + id_order, "id_order=" + (id_order -1));
window.location.href = new_url;