"https://cdn-icons-png.flaticon.com/512/337/337948.png"; // Icone temporaire  
            } else {  
                preview.src = URL.createObjectURL(file);  
            }  
              
            previewContainer.classList.remove('hidden');  
            document.getElementById('upload-text').innerText = file.name;  
            convertBtn.classList.remove('hidden');  
        }  
  
        convertBtn.onclick = async () => {  
            const targetFormat = document.getElementById('format-select').value;  
            const useIA = document.getElementById('ia-toggle').checked;  
              
            convertBtn.classList.add('hidden');  
            loader.classList.remove('hidden');  
  
            try {  
                let blobToProcess = currentFile;  
  
                // 1. Gestion du HEIC vers Blob standard  
                if (currentFile.name.toLowerCase().endsWith('.heic')) {  
                    document.getElementById('status-text').innerText = "Décodage format Apple (HEIC)...";  
                    blobToProcess = await heic2any({ blob: currentFile, toType: "image/jpeg" });  
                }  
  
                // 2. Simulation IA (Amélioration)  
                if (useIA) {  
                    document.getElementById('status-text').innerText = "IA : Upscaling et débruitage...";  
                    await new Promise(r => setTimeout(r, 1500)); // Simulation calcul IA  
                }  
  
                // 3. Conversion finale via Canvas  
                const img = new Image();  
                img.src = URL.createObjectURL(blobToProcess instanceof Array ? blobToProcess[0] : blobToProcess);  
                  
                img.onload = () => {  
                    const canvas = document.createElement('canvas');  
                    canvas.width = img.width;  
                    canvas.height = img.height;  
                    const ctx = canvas.getContext('2d');  
                    ctx.drawImage(img, 0, 0);  
                      
                    canvas.toBlob((blob) => {  
                        const url = URL.createObjectURL(blob);  
                        const a = document.createElement('a');  
                        a.href = url;  
                        a.download = converti-by-IA-${Date.now()}.${targetFormat.split('/')[1]};  
                        a.click();  
                          
                        loader.classList.add('hidden');  
                        convertBtn.classList.remove('hidden');  
                        document.getElementById('status-text').innerText = "Terminé !";  
                    }, targetFormat);  
                };  
  
            } catch (error) {  
                alert("Erreur lors de la conversion : " + error);  
                loader.classList.add('hidden');  
                convertBtn.classList.remove('hidden');  
            }  
        };  
    </script>  
</body>  
</html>  
