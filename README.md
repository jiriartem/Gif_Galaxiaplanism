# Galaxiaplanismo Lab · Intro v5

Del prisma a la espiral en 32 segundos. Dos flujos en sentidos opuestos se curvan y se funden en una nube. Un observador en movimiento revela dos galaxias con inclinaciones distintas.

- [GIF original](Intro-Galaxiaplanismo-v5.gif) · 960 × 600, 20 fps, bucle continuo.
- [Vídeo para LinkedIn](Galaxiaplanismo-LinkedIn-v5.mp4) · 1440 × 900, H.264, 20 fps, sin audio.
- [Guion y notas](Intro-demo-v5.md)

El eclipse y las ondas grises son metáforas visuales. La espiral se genera a partir de una distribución de puntos predefinida. La animación no constituye una simulación física de la energía oscura.

## Reproducir la versión

En Windows con el SDK de .NET 8 o compatible y FFmpeg con libx264, ejecuta desde la raíz del proyecto.

~~~powershell
dotnet run --project film.csproj -c Release
ffmpeg -i outputs/Intro-Galaxiaplanismo-v5.gif -vf "scale=1440:900:flags=lanczos,setsar=1" -r 20 -c:v libx264 -pix_fmt yuv420p -crf 16 -preset fast -movflags +faststart -an outputs/Galaxiaplanismo-LinkedIn-v5.mp4
~~~

Conserva las versiones anteriores al ampliar la introducción.
