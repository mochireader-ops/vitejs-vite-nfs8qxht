import { useEffect, useRef, useState } from "react";

interface Sparkle {
  x: number;
  y: number;
  size: number;
  phase: number;
  speed: number;
  color: string;
}

function heartPoint(t: number) {
  const x = 16 * Math.pow(Math.sin(t), 3);
  const y =
    -(13 * Math.cos(t) -
      5 * Math.cos(2 * t) -
      2 * Math.cos(3 * t) -
      Math.cos(4 * t));
  return { x, y };
}

function buildHeartPath(numSamples: number) {
  const points: { x: number; y: number }[] = [];
  for (let i = 0; i <= numSamples; i++) {
    const t = (i / numSamples) * 2 * Math.PI;
    points.push(heartPoint(t));
  }
  return points;
}

function buildArcLengths(points: { x: number; y: number }[]) {
  const lengths = [0];
  for (let i = 1; i < points.length; i++) {
    const dx = points[i].x - points[i - 1].x;
    const dy = points[i].y - points[i - 1].y;
    lengths.push(lengths[i - 1] + Math.sqrt(dx * dx + dy * dy));
  }
  return lengths;
}

function pointAtLength(
  target: number,
  points: { x: number; y: number }[],
  arcLengths: number[]
): { x: number; y: number; angle: number } {
  const total = arcLengths[arcLengths.length - 1];
  const t = ((target % total) + total) % total;

  let lo = 0;
  let hi = arcLengths.length - 1;

  while (lo < hi - 1) {
    const mid = (lo + hi) >> 1;
    if (arcLengths[mid] <= t) lo = mid;
    else hi = mid;
  }

  const frac =
    (t - arcLengths[lo]) /
    (arcLengths[hi] - arcLengths[lo] || 1);

  const x = points[lo].x + frac * (points[hi].x - points[lo].x);
  const y = points[lo].y + frac * (points[hi].y - points[lo].y);

  const nx =
    points[Math.min(hi + 1, points.length - 1)].x -
    points[Math.max(lo - 1, 0)].x;

  const ny =
    points[Math.min(hi + 1, points.length - 1)].y -
    points[Math.max(lo - 1, 0)].y;

  const angle = Math.atan2(ny, nx);

  return { x, y, angle };
}

function drawSparkle(
  ctx: CanvasRenderingContext2D,
  x: number,
  y: number,
  size: number,
  opacity: number,
  color: string
) {
  ctx.save();
  ctx.globalAlpha = Math.max(0, Math.min(1, opacity));
  ctx.strokeStyle = color;
  ctx.lineWidth = size * 0.18;
  ctx.lineCap = "round";
  ctx.shadowColor = color;
  ctx.shadowBlur = size * 2;

  const arms = [0, Math.PI / 2, Math.PI / 4, -Math.PI / 4];

  for (const a of arms) {
    ctx.beginPath();
    ctx.moveTo(x + Math.cos(a) * size, y + Math.sin(a) * size);
    ctx.lineTo(x - Math.cos(a) * size, y - Math.sin(a) * size);
    ctx.stroke();
  }

  ctx.restore();
}

export default function App() {
  const canvasRef = useRef<HTMLCanvasElement | null>(null);
  const animRef = useRef<number | null>(null);
  const sparklesRef = useRef<Sparkle[]>([]);
  const [visible, setVisible] = useState(false);

  useEffect(() => {
    const timer = setTimeout(() => setVisible(true), 80);
    return () => clearTimeout(timer);
  }, []);

  useEffect(() => {
    const canvas = canvasRef.current;
    if (!canvas) return;

    const ctx = canvas.getContext("2d");
    if (!ctx) return;

    const dpr = window.devicePixelRatio || 1;

    const phrase = "i love you ";
    const sparkleColors = [
      "#ff6b8a",
      "#ff9eb5",
      "#ffccd5",
      "#ffffff",
      "#ffd6e0",
      "#ff4466",
    ];

    function resize() {
      const vw = Math.min(window.innerWidth * 0.9, 680);
      const vh = vw * 1.02;

      canvas.width = vw * dpr;
      canvas.height = vh * dpr;
      canvas.style.width = `${vw}px`;
      canvas.style.height = `${vh}px`;

      ctx.setTransform(1, 0, 0, 1, 0, 0);
      ctx.scale(dpr, dpr);

      const scale = vw / 38;
      const cx = vw / 2;
      const cy = vh / 2 + vw * 0.04;

      const rawPoints = buildHeartPath(3000);
      const arcLengths = buildArcLengths(rawPoints);
      const totalLength = arcLengths[arcLengths.length - 1];

      const fontSize = Math.max(10, Math.round(vw / 42));

      const charCount = Math.floor(
        (totalLength * scale) / (fontSize * 1.22)
      );

      const sparkles: Sparkle[] = [];

      for (let i = 0; i < 60; i++) {
        const pt = pointAtLength(
          (i / 60) * totalLength,
          rawPoints,
          arcLengths
        );

        const offsetR = (Math.random() - 0.5) * scale * 4.5;
        const offsetTheta = Math.random() * 2 * Math.PI;

        sparkles.push({
          x: cx + pt.x * scale + Math.cos(offsetTheta) * offsetR,
          y: cy + pt.y * scale + Math.sin(offsetTheta) * offsetR,
          size: Math.random() * 5 + 3,
          phase: Math.random() * Math.PI * 2,
          speed: 0.6 + Math.random() * 1.2,
          color:
            sparkleColors[
              Math.floor(Math.random() * sparkleColors.length)
            ],
        });
      }

      sparklesRef.current = sparkles;

      return {
        rawPoints,
        arcLengths,
        totalLength,
        scale,
        cx,
        cy,
        charCount,
        fontSize,
      };
    }

    let layout = resize();

    function render(time: number) {
      if (!layout) return;

      const {
        rawPoints,
        arcLengths,
        totalLength,
        scale,
        cx,
        cy,
        charCount,
        fontSize,
      } = layout;

      const vw = canvas.width / dpr;
      const vh = canvas.height / dpr;

      ctx.clearRect(0, 0, vw, vh);

      ctx.font = `bold ${fontSize}px Georgia, serif`;
      ctx.textBaseline = "middle";
      ctx.textAlign = "center";

      const reds = ["#e8001f", "#cc0018", "#ff1a35", "#d4001a", "#ff003a"];

      for (let i = 0; i < charCount; i++) {
        const pt = pointAtLength(
          (i / charCount) * totalLength,
          rawPoints,
          arcLengths
        );

        ctx.save();
        ctx.translate(cx + pt.x * scale, cy + pt.y * scale);
        ctx.rotate(pt.angle);
        ctx.fillStyle = reds[i % reds.length];
        ctx.shadowColor = "#ff003388";
        ctx.shadowBlur = 6;
        ctx.fillText(phrase[i % phrase.length], 0, 0);
        ctx.restore();
      }

      const t = time / 1000;

      for (const sp of sparklesRef.current) {
        const opacity =
          0.5 + 0.5 * Math.sin(t * sp.speed + sp.phase);

        drawSparkle(
          ctx,
          sp.x,
          sp.y,
          sp.size *
            (0.7 + 0.3 * Math.sin(t * sp.speed * 0.7 + sp.phase)),
          opacity,
          sp.color
        );
      }

      const davidSize = Math.round(vw / 9);

      ctx.save();
      ctx.textAlign = "center";
      ctx.textBaseline = "middle";
      ctx.font = `bold italic ${davidSize}px Georgia, serif`;
      ctx.shadowColor = "#ff003388";
      ctx.shadowBlur = 18 + 6 * Math.sin(t * 1.2);

      const pulse = 1 + 0.025 * Math.sin(t * 1.5);

      ctx.translate(cx, cy - vw * 0.01);
      ctx.scale(pulse, pulse);

      ctx.fillStyle = "#cc001a";
      ctx.fillText("David", 0, 0);
      ctx.restore();

      animRef.current = requestAnimationFrame(render);
    }

    animRef.current = requestAnimationFrame(render);

    const handleResize = () => {
      layout = resize();
    };

    window.addEventListener("resize", handleResize);

    return () => {
      if (animRef.current) cancelAnimationFrame(animRef.current);
      window.removeEventListener("resize", handleResize);
    };
  }, []);

  return (
    <div
      style={{
        minHeight: "100vh",
        background:
          "linear-gradient(160deg, #1a0008 0%, #2d0010 40%, #1a0008 100%)",
        display: "flex",
        alignItems: "center",
        justifyContent: "center",
        opacity: visible ? 1 : 0,
        transition: "opacity 1.8s ease",
      }}
    >
      <canvas ref={canvasRef} />
    </div>
  );
}