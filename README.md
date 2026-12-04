# Barcode-
batch sticker scanner 
<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<title>Batch Number Extractor</title>
<script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
</head>
<body>
<div>
<input type="file" id="imageInput" accept="image/*">
<button onclick="processImage()">Extract & QR</button>
</div>
<canvas id="canvas" style="display:none;"></canvas>
<div id="output"></div>
<div id="qrcode"></div>
<script>
async function processImage() {
const fileInput = document.getElementById('imageInput');
if (!fileInput.files[0]) return alert('Upload an image.');
const image = new Image();
image.src = URL.createObjectURL(fileInput.files[0]);
await image.decode();
const canvas = document.getElementById('canvas');
canvas.width = image.width;
canvas.height = image.height;
const ctx = canvas.getContext('2d');
ctx.drawImage(image, 0, 0);
const { data: { text } } = await Tesseract.recognize(canvas, 'eng');
const batches = parseBatchNumbers(text);
const resultString = batches.join('|');
document.getElementById('output').innerText = resultString;
const qrContainer = document.getElementById('qrcode');
qrContainer.innerHTML = '';
new QRCode(qrContainer, resultString);
}
function parseBatchNumbers(rawText) {
const cleaned = rawText.toUpperCase().replace(/[^A-Z0-9\s]/g, ' ');
const tokens = cleaned.split(/\s+/).filter(Boolean);
const results = [];
for (let i = 0; i < tokens.length; i++) {
const curr = tokens[i];
const next = tokens[i + 1] || '';
if (/^(?!G000)[A-Z][A-Z0-9]{2}\d{7}/.test(curr)) {
results.push(curr);
} else if (/^(?!G000)[A-Z][A-Z0-9]{5}/.test(curr) && /^\d{4}$/.test(next)) {
results.push(curr + next);
i++;
}
}
return [...new Set(results)];
}
</script>
</body>
</html>
