<!DOCTYPE html>
<!-- saved from url=(0072)file:///C:/Users/WINDOWS/Downloads/Penilaian_Hasil_Belajar_Siswa_v4.html -->
<html lang="id"><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
  
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Penilaian Hasil Belajar Siswa — UPTD SD Negeri 8 Watopute</title>
  <!-- Tailwind CSS -->
  <script src="file:///C:/Users/WINDOWS/Downloads/Penilaian%20Hasil%20Belajar%20Siswa%20%20terbaru_files/saved_resource"></script>
  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com/">
  <link rel="preconnect" href="https://fonts.gstatic.com/" crossorigin="">
  <link href="file:///C:/Users/WINDOWS/Downloads/Penilaian%20Hasil%20Belajar%20Siswa%20%20terbaru_files/css2" rel="stylesheet">

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: { sans: ['Inter', 'sans-serif'] },
          colors: {
            edu: {
              50: '#eef7f0',
              100: '#d5edd9',
              200: '#addbb6',
              500: '#2e7d32',
              600: '#236928',
              700: '#1b5e20',
              800: '#154a19',
              900: '#0f3812'
            }
          }
        }
      }
    };
  </script>

  <style>
    body {
      font-family: 'Inter', sans-serif;
      background-color: #f4f6f5;
      color: #1e293b;
    }

    /* Scrollbar rapi untuk tabel matriks */
    .table-scroll::-webkit-scrollbar {
      height: 8px;
      width: 8px;
    }
    .table-scroll::-webkit-scrollbar-track {
      background: #e2e8f0;
      border-radius: 6px;
    }
    .table-scroll::-webkit-scrollbar-thumb {
      background: #94a3b8;
      border-radius: 6px;
    }
    .table-scroll::-webkit-scrollbar-thumb:hover {
      background: #64748b;
    }

    /* Animasi */
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(5px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade-in {
      animation: fadeIn 0.2s ease-out forwards;
    }

    /* Input nilai di dalam sel matriks */
    .score-input {
      width: 62px;
      text-align: center;
      padding: 6px 4px;
      border-radius: 8px;
      border: 1px solid #cbd5e1;
      font-size: 0.85rem;
      font-weight: 600;
      transition: all 0.15s;
      background: #ffffff;
    }
    .score-input:focus {
      outline: none;
      border-color: #1b5e20;
      box-shadow: 0 0 0 3px rgba(27, 94, 32, 0.15);
      background: #f0fdf4;
    }
    .score-input::-webkit-outer-spin-button,
    .score-input::-webkit-inner-spin-button {
      -webkit-appearance: none;
      margin: 0;
    }
    .score-input[type=number] {
      -moz-appearance: textfield;
    }

    /* Gaya Cetak Resmi */
    .print-only { display: none; }
    @media print {
      @page {
        size: A4 portrait;
        margin: 20mm 20mm 20mm 20mm;
      }
      body {
        background: #fff !important;
        color: #111827 !important;
        font-size: 11px !important;
      }
      .no-print { display: none !important; }
      .print-only { display: block !important; }
      .print-full {
        margin: 0 !important;
        padding: 0 !important;
        width: 100% !important;
        max-width: 100% !important;
      }
      .print-card {
        border: none !important;
        box-shadow: none !important;
        padding: 0 !important;
        background: transparent !important;
      }
      table {
        width: 100% !important;
        border-collapse: collapse !important;
        font-size: 10px !important;
      }
      th, td {
        border: 1px solid #334155 !important;
        padding: 4px 6px !important;
      }
      th {
        background-color: #e8f5e9 !important;
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
      }
      .score-input, .print-clean-input {
        border: none !important;
        padding: 0 !important;
        width: auto !important;
        background: transparent !important;
        font-size: 10px !important;
        box-shadow: none !important;
      }
      .student-print-sheet {
        page-break-after: always;
        break-after: page;
      }
      .student-print-sheet:last-child {
        page-break-after: auto;
        break-after: auto;
      }

      body.print-sikap-kih-1sheet {
        font-size: 9.5px !important;
      }
      body.print-sikap-kih-1sheet .student-print-sheet {
        border: 1px solid #334155 !important;
        border-radius: 6px !important;
        padding: 10px 12px !important;
        page-break-after: always !important;
        break-after: page !important;
        page-break-inside: avoid !important;
        break-inside: avoid !important;
      }
      body.print-sikap-kih-1sheet .student-print-sheet:last-child {
        page-break-after: auto !important;
        break-after: auto !important;
      }
      body.print-sikap-kih-1sheet table {
        font-size: 8.5px !important;
        margin-bottom: 6px !important;
      }
      body.print-sikap-kih-1sheet th,
      body.print-sikap-kih-1sheet td {
        padding: 2.5px 5px !important;
      }
    }
  </style>
<style>*, ::before, ::after{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }::backdrop{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }/* ! tailwindcss v3.4.17 | MIT License | https://tailwindcss.com */*,::after,::before{box-sizing:border-box;border-width:0;border-style:solid;border-color:#e5e7eb}::after,::before{--tw-content:''}:host,html{line-height:1.5;-webkit-text-size-adjust:100%;-moz-tab-size:4;tab-size:4;font-family:Inter, sans-serif;font-feature-settings:normal;font-variation-settings:normal;-webkit-tap-highlight-color:transparent}body{margin:0;line-height:inherit}hr{height:0;color:inherit;border-top-width:1px}abbr:where([title]){-webkit-text-decoration:underline dotted;text-decoration:underline dotted}h1,h2,h3,h4,h5,h6{font-size:inherit;font-weight:inherit}a{color:inherit;text-decoration:inherit}b,strong{font-weight:bolder}code,kbd,pre,samp{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;font-feature-settings:normal;font-variation-settings:normal;font-size:1em}small{font-size:80%}sub,sup{font-size:75%;line-height:0;position:relative;vertical-align:baseline}sub{bottom:-.25em}sup{top:-.5em}table{text-indent:0;border-color:inherit;border-collapse:collapse}button,input,optgroup,select,textarea{font-family:inherit;font-feature-settings:inherit;font-variation-settings:inherit;font-size:100%;font-weight:inherit;line-height:inherit;letter-spacing:inherit;color:inherit;margin:0;padding:0}button,select{text-transform:none}button,input:where([type=button]),input:where([type=reset]),input:where([type=submit]){-webkit-appearance:button;background-color:transparent;background-image:none}:-moz-focusring{outline:auto}:-moz-ui-invalid{box-shadow:none}progress{vertical-align:baseline}::-webkit-inner-spin-button,::-webkit-outer-spin-button{height:auto}[type=search]{-webkit-appearance:textfield;outline-offset:-2px}::-webkit-search-decoration{-webkit-appearance:none}::-webkit-file-upload-button{-webkit-appearance:button;font:inherit}summary{display:list-item}blockquote,dd,dl,figure,h1,h2,h3,h4,h5,h6,hr,p,pre{margin:0}fieldset{margin:0;padding:0}legend{padding:0}menu,ol,ul{list-style:none;margin:0;padding:0}dialog{padding:0}textarea{resize:vertical}input::placeholder,textarea::placeholder{opacity:1;color:#9ca3af}[role=button],button{cursor:pointer}:disabled{cursor:default}audio,canvas,embed,iframe,img,object,svg,video{display:block;vertical-align:middle}img,video{max-width:100%;height:auto}[hidden]:where(:not([hidden=until-found])){display:none}.fixed{position:fixed}.absolute{position:absolute}.relative{position:relative}.sticky{position:sticky}.inset-0{inset:0px}.bottom-5{bottom:1.25rem}.left-0{left:0px}.left-3{left:0.75rem}.right-5{right:1.25rem}.top-0{top:0px}.top-1\/2{top:50%}.z-20{z-index:20}.z-30{z-index:30}.z-40{z-index:40}.z-50{z-index:50}.col-span-2{grid-column:span 2 / span 2}.mx-auto{margin-left:auto;margin-right:auto}.mb-1{margin-bottom:0.25rem}.mb-3{margin-bottom:0.75rem}.mb-4{margin-bottom:1rem}.mt-0\.5{margin-top:0.125rem}.mt-1{margin-top:0.25rem}.mt-1\.5{margin-top:0.375rem}.mt-10{margin-top:2.5rem}.mt-3{margin-top:0.75rem}.mt-4{margin-top:1rem}.mt-5{margin-top:1.25rem}.block{display:block}.inline-block{display:inline-block}.flex{display:flex}.inline-flex{display:inline-flex}.grid{display:grid}.hidden{display:none}.h-10{height:2.5rem}.h-12{height:3rem}.h-16{height:4rem}.h-2{height:0.5rem}.h-4{height:1rem}.h-5{height:1.25rem}.h-6{height:1.5rem}.h-screen{height:100vh}.h-3{height:0.75rem}.h-full{height:100%}.min-h-screen{min-height:100vh}.w-10{width:2.5rem}.w-12{width:3rem}.w-2{width:0.5rem}.w-20{width:5rem}.w-24{width:6rem}.w-28{width:7rem}.w-32{width:8rem}.w-36{width:9rem}.w-4{width:1rem}.w-40{width:10rem}.w-44{width:11rem}.w-48{width:12rem}.w-5{width:1.25rem}.w-6{width:1.5rem}.w-64{width:16rem}.w-full{width:100%}.min-w-0{min-width:0px}.min-w-\[200px\]{min-width:200px}.min-w-\[220px\]{min-width:220px}.min-w-\[105px\]{min-width:105px}.min-w-\[170px\]{min-width:170px}.min-w-\[260px\]{min-width:260px}.min-w-\[130px\]{min-width:130px}.min-w-\[135px\]{min-width:135px}.min-w-\[190px\]{min-width:190px}.min-w-\[92px\]{min-width:92px}.min-w-\[125px\]{min-width:125px}.min-w-\[140px\]{min-width:140px}.min-w-\[180px\]{min-width:180px}.max-w-3xl{max-width:48rem}.max-w-7xl{max-width:80rem}.max-w-md{max-width:28rem}.max-w-sm{max-width:24rem}.flex-1{flex:1 1 0%}.shrink-0{flex-shrink:0}.border-collapse{border-collapse:collapse}.-translate-x-full{--tw-translate-x:-100%;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.-translate-y-1\/2{--tw-translate-y:-50%;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.list-disc{list-style-type:disc}.list-decimal{list-style-type:decimal}.grid-cols-1{grid-template-columns:repeat(1, minmax(0, 1fr))}.grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.flex-col{flex-direction:column}.flex-wrap{flex-wrap:wrap}.items-start{align-items:flex-start}.items-end{align-items:flex-end}.items-center{align-items:center}.justify-center{justify-content:center}.justify-between{justify-content:space-between}.gap-1\.5{gap:0.375rem}.gap-2{gap:0.5rem}.gap-2\.5{gap:0.625rem}.gap-3{gap:0.75rem}.gap-3\.5{gap:0.875rem}.gap-4{gap:1rem}.gap-5{gap:1.25rem}.gap-8{gap:2rem}.gap-1{gap:0.25rem}.space-y-1 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.25rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.25rem * var(--tw-space-y-reverse))}.space-y-1\.5 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.375rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.375rem * var(--tw-space-y-reverse))}.space-y-2 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.5rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.5rem * var(--tw-space-y-reverse))}.space-y-3 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.75rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.75rem * var(--tw-space-y-reverse))}.space-y-3\.5 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.875rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.875rem * var(--tw-space-y-reverse))}.space-y-4 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1rem * var(--tw-space-y-reverse))}.space-y-5 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1.25rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1.25rem * var(--tw-space-y-reverse))}.space-y-6 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1.5rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1.5rem * var(--tw-space-y-reverse))}.space-y-0\.5 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.125rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.125rem * var(--tw-space-y-reverse))}.divide-y > :not([hidden]) ~ :not([hidden]){--tw-divide-y-reverse:0;border-top-width:calc(1px * calc(1 - var(--tw-divide-y-reverse)));border-bottom-width:calc(1px * var(--tw-divide-y-reverse))}.divide-slate-200 > :not([hidden]) ~ :not([hidden]){--tw-divide-opacity:1;border-color:rgb(226 232 240 / var(--tw-divide-opacity, 1))}.overflow-hidden{overflow:hidden}.overflow-x-auto{overflow-x:auto}.overflow-y-auto{overflow-y:auto}.truncate{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}.whitespace-nowrap{white-space:nowrap}.rounded{border-radius:0.25rem}.rounded-2xl{border-radius:1rem}.rounded-full{border-radius:9999px}.rounded-lg{border-radius:0.5rem}.rounded-md{border-radius:0.375rem}.rounded-xl{border-radius:0.75rem}.border{border-width:1px}.border-b{border-bottom-width:1px}.border-b-2{border-bottom-width:2px}.border-t{border-top-width:1px}.border-amber-200{--tw-border-opacity:1;border-color:rgb(253 230 138 / var(--tw-border-opacity, 1))}.border-edu-100{--tw-border-opacity:1;border-color:rgb(213 237 217 / var(--tw-border-opacity, 1))}.border-edu-200{--tw-border-opacity:1;border-color:rgb(173 219 182 / var(--tw-border-opacity, 1))}.border-edu-900{--tw-border-opacity:1;border-color:rgb(15 56 18 / var(--tw-border-opacity, 1))}.border-rose-200{--tw-border-opacity:1;border-color:rgb(254 205 211 / var(--tw-border-opacity, 1))}.border-slate-200{--tw-border-opacity:1;border-color:rgb(226 232 240 / var(--tw-border-opacity, 1))}.border-slate-300{--tw-border-opacity:1;border-color:rgb(203 213 225 / var(--tw-border-opacity, 1))}.border-slate-900{--tw-border-opacity:1;border-color:rgb(15 23 42 / var(--tw-border-opacity, 1))}.border-white\/15{border-color:rgb(255 255 255 / 0.15)}.border-white\/20{border-color:rgb(255 255 255 / 0.2)}.border-edu-800{--tw-border-opacity:1;border-color:rgb(21 74 25 / var(--tw-border-opacity, 1))}.border-slate-400{--tw-border-opacity:1;border-color:rgb(148 163 184 / var(--tw-border-opacity, 1))}.border-slate-700{--tw-border-opacity:1;border-color:rgb(51 65 85 / var(--tw-border-opacity, 1))}.border-edu-200\/80{border-color:rgb(173 219 182 / 0.8)}.border-edu-700{--tw-border-opacity:1;border-color:rgb(27 94 32 / var(--tw-border-opacity, 1))}.border-sky-200{--tw-border-opacity:1;border-color:rgb(186 230 253 / var(--tw-border-opacity, 1))}.border-emerald-200{--tw-border-opacity:1;border-color:rgb(167 243 208 / var(--tw-border-opacity, 1))}.bg-\[\#f4f6f5\]{--tw-bg-opacity:1;background-color:rgb(244 246 245 / var(--tw-bg-opacity, 1))}.bg-amber-100{--tw-bg-opacity:1;background-color:rgb(254 243 199 / var(--tw-bg-opacity, 1))}.bg-amber-50{--tw-bg-opacity:1;background-color:rgb(255 251 235 / var(--tw-bg-opacity, 1))}.bg-amber-600{--tw-bg-opacity:1;background-color:rgb(217 119 6 / var(--tw-bg-opacity, 1))}.bg-edu-100{--tw-bg-opacity:1;background-color:rgb(213 237 217 / var(--tw-bg-opacity, 1))}.bg-edu-50{--tw-bg-opacity:1;background-color:rgb(238 247 240 / var(--tw-bg-opacity, 1))}.bg-edu-700{--tw-bg-opacity:1;background-color:rgb(27 94 32 / var(--tw-bg-opacity, 1))}.bg-edu-800{--tw-bg-opacity:1;background-color:rgb(21 74 25 / var(--tw-bg-opacity, 1))}.bg-emerald-100{--tw-bg-opacity:1;background-color:rgb(209 250 229 / var(--tw-bg-opacity, 1))}.bg-emerald-500{--tw-bg-opacity:1;background-color:rgb(16 185 129 / var(--tw-bg-opacity, 1))}.bg-emerald-600{--tw-bg-opacity:1;background-color:rgb(5 150 105 / var(--tw-bg-opacity, 1))}.bg-rose-100{--tw-bg-opacity:1;background-color:rgb(255 228 230 / var(--tw-bg-opacity, 1))}.bg-rose-50{--tw-bg-opacity:1;background-color:rgb(255 241 242 / var(--tw-bg-opacity, 1))}.bg-rose-600{--tw-bg-opacity:1;background-color:rgb(225 29 72 / var(--tw-bg-opacity, 1))}.bg-sky-100{--tw-bg-opacity:1;background-color:rgb(224 242 254 / var(--tw-bg-opacity, 1))}.bg-sky-600{--tw-bg-opacity:1;background-color:rgb(2 132 199 / var(--tw-bg-opacity, 1))}.bg-slate-100{--tw-bg-opacity:1;background-color:rgb(241 245 249 / var(--tw-bg-opacity, 1))}.bg-slate-50{--tw-bg-opacity:1;background-color:rgb(248 250 252 / var(--tw-bg-opacity, 1))}.bg-slate-800{--tw-bg-opacity:1;background-color:rgb(30 41 59 / var(--tw-bg-opacity, 1))}.bg-slate-900\/50{background-color:rgb(15 23 42 / 0.5)}.bg-white{--tw-bg-opacity:1;background-color:rgb(255 255 255 / var(--tw-bg-opacity, 1))}.bg-white\/10{background-color:rgb(255 255 255 / 0.1)}.bg-white\/15{background-color:rgb(255 255 255 / 0.15)}.bg-slate-300{--tw-bg-opacity:1;background-color:rgb(203 213 225 / var(--tw-bg-opacity, 1))}.bg-emerald-50{--tw-bg-opacity:1;background-color:rgb(236 253 245 / var(--tw-bg-opacity, 1))}.bg-slate-50\/60{background-color:rgb(248 250 252 / 0.6)}.bg-edu-50\/70{background-color:rgb(238 247 240 / 0.7)}.bg-edu-900{--tw-bg-opacity:1;background-color:rgb(15 56 18 / var(--tw-bg-opacity, 1))}.bg-edu-50\/50{background-color:rgb(238 247 240 / 0.5)}.bg-emerald-50\/50{background-color:rgb(236 253 245 / 0.5)}.bg-rose-500\/80{background-color:rgb(244 63 94 / 0.8)}.bg-gradient-to-br{background-image:linear-gradient(to bottom right, var(--tw-gradient-stops))}.bg-gradient-to-r{background-image:linear-gradient(to right, var(--tw-gradient-stops))}.from-edu-700{--tw-gradient-from:#1b5e20 var(--tw-gradient-from-position);--tw-gradient-to:rgb(27 94 32 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.from-edu-800{--tw-gradient-from:#154a19 var(--tw-gradient-from-position);--tw-gradient-to:rgb(21 74 25 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.from-edu-900{--tw-gradient-from:#0f3812 var(--tw-gradient-from-position);--tw-gradient-to:rgb(15 56 18 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.via-edu-800{--tw-gradient-to:rgb(21 74 25 / 0)  var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), #154a19 var(--tw-gradient-via-position), var(--tw-gradient-to)}.to-edu-700{--tw-gradient-to:#1b5e20 var(--tw-gradient-to-position)}.to-edu-800{--tw-gradient-to:#154a19 var(--tw-gradient-to-position)}.to-slate-900{--tw-gradient-to:#0f172a var(--tw-gradient-to-position)}.p-2{padding:0.5rem}.p-3{padding:0.75rem}.p-3\.5{padding:0.875rem}.p-4{padding:1rem}.p-5{padding:1.25rem}.p-6{padding:1.5rem}.p-2\.5{padding:0.625rem}.px-2{padding-left:0.5rem;padding-right:0.5rem}.px-2\.5{padding-left:0.625rem;padding-right:0.625rem}.px-3{padding-left:0.75rem;padding-right:0.75rem}.px-3\.5{padding-left:0.875rem;padding-right:0.875rem}.px-4{padding-left:1rem;padding-right:1rem}.px-5{padding-left:1.25rem;padding-right:1.25rem}.py-0\.5{padding-top:0.125rem;padding-bottom:0.125rem}.py-1{padding-top:0.25rem;padding-bottom:0.25rem}.py-1\.5{padding-top:0.375rem;padding-bottom:0.375rem}.py-2{padding-top:0.5rem;padding-bottom:0.5rem}.py-2\.5{padding-top:0.625rem;padding-bottom:0.625rem}.py-3{padding-top:0.75rem;padding-bottom:0.75rem}.py-3\.5{padding-top:0.875rem;padding-bottom:0.875rem}.px-1\.5{padding-left:0.375rem;padding-right:0.375rem}.pb-1{padding-bottom:0.25rem}.pb-3{padding-bottom:0.75rem}.pl-9{padding-left:2.25rem}.pr-3\.5{padding-right:0.875rem}.pt-2{padding-top:0.5rem}.pt-3{padding-top:0.75rem}.pt-4{padding-top:1rem}.pb-2{padding-bottom:0.5rem}.pl-5{padding-left:1.25rem}.pl-4{padding-left:1rem}.pt-1\.5{padding-top:0.375rem}.pt-1{padding-top:0.25rem}.text-left{text-align:left}.text-center{text-align:center}.text-right{text-align:right}.font-mono{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace}.text-2xl{font-size:1.5rem;line-height:2rem}.text-\[10px\]{font-size:10px}.text-\[11px\]{font-size:11px}.text-base{font-size:1rem;line-height:1.5rem}.text-lg{font-size:1.125rem;line-height:1.75rem}.text-sm{font-size:0.875rem;line-height:1.25rem}.text-xs{font-size:0.75rem;line-height:1rem}.font-bold{font-weight:700}.font-extrabold{font-weight:800}.font-medium{font-weight:500}.font-semibold{font-weight:600}.font-normal{font-weight:400}.uppercase{text-transform:uppercase}.leading-tight{line-height:1.25}.tracking-wide{letter-spacing:0.025em}.tracking-wider{letter-spacing:0.05em}.tracking-widest{letter-spacing:0.1em}.text-amber-700{--tw-text-opacity:1;color:rgb(180 83 9 / var(--tw-text-opacity, 1))}.text-amber-800{--tw-text-opacity:1;color:rgb(146 64 14 / var(--tw-text-opacity, 1))}.text-edu-700{--tw-text-opacity:1;color:rgb(27 94 32 / var(--tw-text-opacity, 1))}.text-edu-800{--tw-text-opacity:1;color:rgb(21 74 25 / var(--tw-text-opacity, 1))}.text-edu-900{--tw-text-opacity:1;color:rgb(15 56 18 / var(--tw-text-opacity, 1))}.text-emerald-100{--tw-text-opacity:1;color:rgb(209 250 229 / var(--tw-text-opacity, 1))}.text-emerald-200{--tw-text-opacity:1;color:rgb(167 243 208 / var(--tw-text-opacity, 1))}.text-emerald-200\/90{color:rgb(167 243 208 / 0.9)}.text-emerald-300\/80{color:rgb(110 231 183 / 0.8)}.text-emerald-700{--tw-text-opacity:1;color:rgb(4 120 87 / var(--tw-text-opacity, 1))}.text-emerald-800{--tw-text-opacity:1;color:rgb(6 95 70 / var(--tw-text-opacity, 1))}.text-indigo-700{--tw-text-opacity:1;color:rgb(67 56 202 / var(--tw-text-opacity, 1))}.text-rose-600{--tw-text-opacity:1;color:rgb(225 29 72 / var(--tw-text-opacity, 1))}.text-rose-700{--tw-text-opacity:1;color:rgb(190 18 60 / var(--tw-text-opacity, 1))}.text-rose-800{--tw-text-opacity:1;color:rgb(159 18 57 / var(--tw-text-opacity, 1))}.text-sky-700{--tw-text-opacity:1;color:rgb(3 105 161 / var(--tw-text-opacity, 1))}.text-sky-800{--tw-text-opacity:1;color:rgb(7 89 133 / var(--tw-text-opacity, 1))}.text-slate-400{--tw-text-opacity:1;color:rgb(148 163 184 / var(--tw-text-opacity, 1))}.text-slate-500{--tw-text-opacity:1;color:rgb(100 116 139 / var(--tw-text-opacity, 1))}.text-slate-600{--tw-text-opacity:1;color:rgb(71 85 105 / var(--tw-text-opacity, 1))}.text-slate-700{--tw-text-opacity:1;color:rgb(51 65 85 / var(--tw-text-opacity, 1))}.text-slate-800{--tw-text-opacity:1;color:rgb(30 41 59 / var(--tw-text-opacity, 1))}.text-white{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.text-emerald-50{--tw-text-opacity:1;color:rgb(236 253 245 / var(--tw-text-opacity, 1))}.underline{-webkit-text-decoration-line:underline;text-decoration-line:underline}.shadow-2xl{--tw-shadow:0 25px 50px -12px rgb(0 0 0 / 0.25);--tw-shadow-colored:0 25px 50px -12px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-lg{--tw-shadow:0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 10px 15px -3px var(--tw-shadow-color), 0 4px 6px -4px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-sm{--tw-shadow:0 1px 2px 0 rgb(0 0 0 / 0.05);--tw-shadow-colored:0 1px 2px 0 var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-xl{--tw-shadow:0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 20px 25px -5px var(--tw-shadow-color), 0 8px 10px -6px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.backdrop-blur-sm{--tw-backdrop-blur:blur(4px);-webkit-backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia)}.transition{transition-property:color, background-color, border-color, fill, stroke, opacity, box-shadow, transform, filter, -webkit-text-decoration-color, -webkit-backdrop-filter;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter, -webkit-text-decoration-color, -webkit-backdrop-filter;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.transition-transform{transition-property:transform;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.transition-all{transition-property:all;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.duration-200{transition-duration:200ms}.duration-300{transition-duration:300ms}.hover\:border-edu-600:hover{--tw-border-opacity:1;border-color:rgb(35 105 40 / var(--tw-border-opacity, 1))}.hover\:bg-amber-700:hover{--tw-bg-opacity:1;background-color:rgb(180 83 9 / var(--tw-bg-opacity, 1))}.hover\:bg-edu-50\/50:hover{background-color:rgb(238 247 240 / 0.5)}.hover\:bg-edu-800:hover{--tw-bg-opacity:1;background-color:rgb(21 74 25 / var(--tw-bg-opacity, 1))}.hover\:bg-emerald-700:hover{--tw-bg-opacity:1;background-color:rgb(4 120 87 / var(--tw-bg-opacity, 1))}.hover\:bg-rose-100:hover{--tw-bg-opacity:1;background-color:rgb(255 228 230 / var(--tw-bg-opacity, 1))}.hover\:bg-rose-700:hover{--tw-bg-opacity:1;background-color:rgb(190 18 60 / var(--tw-bg-opacity, 1))}.hover\:bg-sky-500:hover{--tw-bg-opacity:1;background-color:rgb(14 165 233 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-100:hover{--tw-bg-opacity:1;background-color:rgb(241 245 249 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-200:hover{--tw-bg-opacity:1;background-color:rgb(226 232 240 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-900:hover{--tw-bg-opacity:1;background-color:rgb(15 23 42 / var(--tw-bg-opacity, 1))}.hover\:bg-white\/10:hover{background-color:rgb(255 255 255 / 0.1)}.hover\:bg-white\/20:hover{background-color:rgb(255 255 255 / 0.2)}.hover\:bg-edu-100:hover{--tw-bg-opacity:1;background-color:rgb(213 237 217 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-50\/70:hover{background-color:rgb(248 250 252 / 0.7)}.hover\:bg-rose-600:hover{--tw-bg-opacity:1;background-color:rgb(225 29 72 / var(--tw-bg-opacity, 1))}.hover\:bg-amber-100:hover{--tw-bg-opacity:1;background-color:rgb(254 243 199 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-50:hover{--tw-bg-opacity:1;background-color:rgb(248 250 252 / var(--tw-bg-opacity, 1))}.focus\:outline-none:focus{outline:2px solid transparent;outline-offset:2px}.focus\:ring-2:focus{--tw-ring-offset-shadow:var(--tw-ring-inset) 0 0 0 var(--tw-ring-offset-width) var(--tw-ring-offset-color);--tw-ring-shadow:var(--tw-ring-inset) 0 0 0 calc(2px + var(--tw-ring-offset-width)) var(--tw-ring-color);box-shadow:var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow, 0 0 #0000)}.focus\:ring-edu-600:focus{--tw-ring-opacity:1;--tw-ring-color:rgb(35 105 40 / var(--tw-ring-opacity, 1))}@media (min-width: 640px){.sm\:col-span-2{grid-column:span 2 / span 2}.sm\:col-span-3{grid-column:span 3 / span 3}.sm\:col-span-5{grid-column:span 5 / span 5}.sm\:col-span-6{grid-column:span 6 / span 6}.sm\:inline{display:inline}.sm\:inline-flex{display:inline-flex}.sm\:grid-cols-12{grid-template-columns:repeat(12, minmax(0, 1fr))}.sm\:grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.sm\:grid-cols-3{grid-template-columns:repeat(3, minmax(0, 1fr))}.sm\:grid-cols-4{grid-template-columns:repeat(4, minmax(0, 1fr))}.sm\:flex-row{flex-direction:row}.sm\:items-end{align-items:flex-end}.sm\:items-center{align-items:center}.sm\:gap-4{gap:1rem}.sm\:p-5{padding:1.25rem}.sm\:p-6{padding:1.5rem}.sm\:p-7{padding:1.75rem}.sm\:px-6{padding-left:1.5rem;padding-right:1.5rem}.sm\:text-3xl{font-size:1.875rem;line-height:2.25rem}.sm\:text-base{font-size:1rem;line-height:1.5rem}.sm\:text-lg{font-size:1.125rem;line-height:1.75rem}.sm\:text-sm{font-size:0.875rem;line-height:1.25rem}}@media (min-width: 768px){.md\:grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.md\:flex-row{flex-direction:row}.md\:items-center{align-items:center}}@media (min-width: 1024px){.lg\:sticky{position:sticky}.lg\:col-span-1{grid-column:span 1 / span 1}.lg\:hidden{display:none}.lg\:translate-x-0{--tw-translate-x:0px;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.lg\:grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.lg\:grid-cols-5{grid-template-columns:repeat(5, minmax(0, 1fr))}.lg\:flex-row{flex-direction:row}.lg\:items-end{align-items:flex-end}.lg\:items-center{align-items:center}}</style></head>
<body class="min-h-screen flex bg-[#f4f6f5]">

  <!-- LOCK SCREEN / HALAMAN PASSWORD AWAL -->
  <div id="authLockScreen" class="fixed inset-0 z-50 flex items-center justify-center bg-gradient-to-br from-edu-900 via-edu-800 to-slate-900 p-4 no-print hidden">
    <div class="bg-white rounded-2xl shadow-2xl max-w-md w-full p-6 sm:p-7 border border-edu-100 animate-fade-in">
      <div class="flex items-center gap-3 mb-4">
        <div class="w-12 h-12 rounded-xl bg-edu-700 text-white flex items-center justify-center shadow-sm shrink-0">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"></path>
          </svg>
        </div>
        <div>
          <h1 class="text-lg font-extrabold text-slate-800 leading-tight">e-Nilai Kurmer</h1>
          <p class="text-xs font-semibold text-edu-700">UPTD SD Negeri 8 Watopute</p>
        </div>
      </div>

      <p class="text-xs font-semibold text-amber-800 bg-amber-50 border border-amber-200 rounded-lg px-3 py-2">
          UNTUK MEMBUKA APLIKASI HUBUNGI NO WA 085240714068
        </p>
      </div>

      <form onsubmit="submitAppPassword(event)" class="space-y-3.5">
        <div>
          <label for="appPasswordInput" class="block text-xs font-bold text-slate-700 mb-1">Masukkan Password</label>
          <input id="appPasswordInput" type="password" required="" placeholder="Masukkan password aplikasi" class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-edu-600">
          <p id="appPasswordError" class="hidden text-xs font-semibold text-rose-600 mt-1.5">Password salah. Silakan coba lagi.</p>
        </div>
        <button type="submit" class="w-full py-2.5 rounded-xl bg-edu-700 hover:bg-edu-800 text-white text-sm font-bold transition shadow-sm">
          Masuk Aplikasi
        </button>
      </form>

      <p class="text-[11px] text-slate-500 text-center mt-4">
        DIKEMBANGKAN OLEH ISRUM SORNANTO, S.Pd.Gr • UPTD SDN 8 WATOPUTE
      </p>
    </div>
  

  <!-- Overlay Sidebar Mobile -->
  <div id="sidebarOverlay" onclick="toggleSidebar(false)" class="fixed inset-0 bg-slate-900/50 z-30 hidden lg:hidden no-print"></div>

  <!-- Sidebar Navigasi -->
  <aside id="sidebar" class="fixed lg:sticky top-0 left-0 z-40 h-screen w-64 bg-edu-800 text-white flex flex-col transition-transform duration-200 -translate-x-full lg:translate-x-0 shadow-xl shrink-0 no-print">
    <!-- Brand -->
    <div class="p-5 border-b border-white/15 flex items-center gap-3">
      <div class="w-10 h-10 rounded-xl bg-white/15 flex items-center justify-center border border-white/20 shrink-0">
        <svg class="w-6 h-6 text-emerald-100" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.042A8.967 8.967 0 006 3.75c-1.052 0-2.062.18-3 .512v14.25A8.987 8.987 0 016 18c2.305 0 4.408.867 6 2.292m0-14.25a8.966 8.966 0 016-2.292c1.052 0 2.062.18 3 .512v14.25A8.987 8.987 0 0018 18a8.967 8.967 0 00-6 2.292m0-14.25v14.25"></path>
        </svg>
      </div>
      <div class="min-w-0">
        <h1 class="font-bold text-sm leading-tight truncate">e-Nilai Kurmer</h1>
        <p id="sidebarSchoolName" class="text-[11px] text-emerald-200 truncate">UPTD SD Negeri 7 Watopute</p>
      </div>
    </div>

    <!-- Menu List -->
    <nav class="flex-1 overflow-y-auto p-3 space-y-1">
      <p class="px-3 pt-2 pb-1 text-[10px] font-bold uppercase tracking-wider text-emerald-300/80">Menu Utama</p>

      <button data-nav="dashboard" onclick="navigate('dashboard')" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition text-emerald-100 hover:bg-white/10">
        <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path>
        </svg>
        <span>Dashboard</span>
      </button>

      <button data-nav="siswa" onclick="navigate('siswa')" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition text-emerald-100 hover:bg-white/10">
        <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0z"></path>
        </svg>
        <span>Data Siswa</span>
      </button>

      <button data-nav="absensi" onclick="navigate('absensi')" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition text-emerald-100 hover:bg-white/10">
        <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"></path>
        </svg>
        <span>Absensi Harian</span>
      </button>

      <button data-nav="mapel" onclick="navigate('mapel')" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition text-emerald-100 hover:bg-white/10">
        <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M12 6v6m0 0v6m0-6h6m-6 0H6"></path>
        </svg>
        <span>Tambah Mapel</span>
      </button>

      <button data-nav="penilaian" onclick="navigate('penilaian')" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition text-emerald-100 hover:bg-white/10">
        <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4"></path>
        </svg>
        <span>Kolom Penilaian</span>
      </button>

      <p class="px-3 pt-4 pb-1 text-[10px] font-bold uppercase tracking-wider text-emerald-300/80">Penguatan Karakter &amp; Kegiatan</p>

      <button data-nav="ekskul" onclick="navigate('ekskul')" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition text-emerald-100 hover:bg-white/10">
        <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M11.049 2.927c.3-.921 1.603-.921 1.902 0l1.519 4.674a1 1 0 00.95.69h4.915c.969 0 1.371 1.24.588 1.81l-3.976 2.888a1 1 0 00-.363 1.118l1.518 4.674c.3.922-.755 1.688-1.538 1.118l-3.976-2.888a1 1 0 00-1.176 0l-3.976 2.888c-.783.57-1.838-.197-1.538-1.118l1.518-4.674a1 1 0 00-.363-1.118l-3.976-2.888c-.784-.57-.38-1.81.588-1.81h4.914a1 1 0 00.951-.69l1.519-4.674z"></path>
        </svg>
        <span>Ekskul &amp; Absensi</span>
      </button>

      <button data-nav="kebiasaan" onclick="navigate('kebiasaan')" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition text-emerald-100 hover:bg-white/10">
        <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path>
        </svg>
        <span>7 Kebiasaan Hebat</span>
      </button>

      <button data-nav="sikap" onclick="navigate('sikap')" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition bg-white text-edu-800 shadow-sm font-bold">
        <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"></path>
        </svg>
        <span>Penilaian Sikap</span>
      </button>

      <button data-nav="print_sikap_kih" onclick="navigate('print_sikap_kih')" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition text-emerald-100 hover:bg-white/10">
        <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z"></path>
        </svg>
        <span>Print Sikap &amp; 7 KIH</span>
      </button>

      <button data-nav="kokurikuler" onclick="navigate('kokurikuler')" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition text-emerald-100 hover:bg-white/10">
        <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10"></path>
        </svg>
        <span>Kokurikuler</span>
      </button>

      <p class="px-3 pt-4 pb-1 text-[10px] font-bold uppercase tracking-wider text-emerald-300/80">Pendukung &amp; Laporan</p>

      <button data-nav="leger" onclick="navigate('leger')" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition text-emerald-100 hover:bg-white/10">
        <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M3 10h18M3 14h18m-9-4v8m-7 0h14a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v8a2 2 0 002 2z"></path>
        </svg>
        <span>Rekap Leger</span>
      </button>

      <button data-nav="laporan" onclick="navigate('laporan')" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition text-emerald-100 hover:bg-white/10">
        <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M9 17v-2m3 2v-4m3 4v-6m2 10H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"></path>
        </svg>
        <span>Laporan Pendidikan</span>
      </button>

      <button data-nav="cadangan" onclick="navigate('cadangan')" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition text-emerald-100 hover:bg-white/10">
        <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"></path>
        </svg>
        <span>Cadangan Data</span>
      </button>

      <button data-nav="pengaturan" onclick="navigate('pengaturan')" class="nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition text-emerald-100 hover:bg-white/10">
        <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"></path>
          <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path>
        </svg>
        <span>Pengaturan Sekolah</span>
      </button>
    </nav>

    <!-- Footer Sidebar -->
    <div class="p-4 border-t border-white/15 text-[11px] text-emerald-200/90 space-y-2">
      <div>
        <p id="sidebarClassInfo" class="font-semibold text-white">Kelas 5 • Sem 2 (genap)</p>
        <p id="sidebarYearInfo">TA 2026/2027</p>
      </div>
      <button onclick="lockApp()" class="w-full py-1.5 px-3 rounded-lg bg-white/10 hover:bg-white/20 text-white font-semibold transition text-xs">
        Kunci Aplikasi
      </button>
    </div>
  </aside>

  <!-- Konten Utama -->
  <div class="flex-1 flex flex-col min-w-0">

    <!-- Topbar -->
    <header class="bg-white border-b border-slate-200 px-4 sm:px-6 py-3.5 flex items-center justify-between gap-4 sticky top-0 z-20 no-print">
      <div class="flex items-center gap-3 min-w-0">
        <button onclick="toggleSidebar(true)" class="lg:hidden p-2 rounded-lg text-slate-600 hover:bg-slate-100">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"></path>
          </svg>
        </button>
        <div class="min-w-0">
          <h2 id="pageTitle" class="text-lg font-bold text-slate-800 truncate">Penilaian Sikap</h2>
          <p id="pageSubtitle" class="text-xs text-slate-500 truncate">8 Dimensi Profil Lulusan, deskripsi otomatis &amp; cetak per siswa</p>
        </div>
      </div>

      <div class="flex items-center gap-2 shrink-0">
        <span class="hidden sm:inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-edu-50 text-edu-700 text-xs font-semibold border border-edu-100">
          <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
          Tersimpan Otomatis
        </span>
        <button onclick="printReport()" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-900 text-white text-xs sm:text-sm font-semibold transition">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z"></path>
          </svg>
          <span class="hidden sm:inline">Cetak / PDF</span>
        </button>
        <button onclick="exportAllWord()" title="Print Semua dalam bentuk Word (.doc)" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-sky-700 hover:bg-sky-800 text-white text-xs sm:text-sm font-semibold transition">
          <span>Word</span>
        </button>
        <button onclick="printAllPDF()" title="Print Semua dalam bentuk PDF" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-edu-700 hover:bg-edu-800 text-white text-xs sm:text-sm font-semibold transition">
          <span>PDF</span>
        </button>
      </div>
    </header>

    <!-- Kop Surat Khusus Cetak -->
    <div class="print-only text-center border-b-2 border-slate-900 pb-3 mb-4 px-2">
      <p class="text-[11px] uppercase tracking-widest font-semibold text-slate-700">Pemerintah Kabupaten Muna • Dinas Pendidikan dan Kebudayaan</p>
      <h2 id="printSchoolName" class="text-lg font-extrabold uppercase tracking-wide mt-0.5">UPTD SD Negeri 7 Watopute</h2>
      <p class="text-[11px] text-slate-700">Kecamatan Watopute, Kabupaten Muna, Sulawesi Tenggara</p>
      <h3 id="printReportTitle" class="text-sm font-bold uppercase mt-3 underline">Lembar Penilaian Sikap Siswa</h3>
      <p id="printReportMeta" class="text-[11px] text-slate-700 mt-1">Kelas 5 • Semester 2 (genap) • Tahun Ajaran 2026/2027</p>
    </div>

    <!-- Area Halaman Dinamis -->
    <main class="flex-1 p-4 sm:p-6 max-w-7xl w-full mx-auto space-y-6 print-full">

      <!-- 1. DASHBOARD -->
      <section id="view-dashboard" class="view-section space-y-6 animate-fade-in hidden">
        <!-- Banner Pengembang di Dashboard -->
        <div class="bg-gradient-to-r from-edu-800 to-edu-700 text-white rounded-2xl p-5 shadow-sm border border-edu-900 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div>
            <p class="text-[11px] uppercase tracking-widest font-bold text-emerald-200">Identitas Aplikasi</p>
            <h3 class="text-base sm:text-lg font-extrabold tracking-wide mt-0.5">DIKEMBANGKAN OLEH ISRUM SORNANTO, S.Pd.Gr</h3>
            <p class="text-xs sm:text-sm font-semibold text-emerald-100">UPTD SDN 8 WATOPUTE</p>
          </div>
          <span class="inline-flex items-center px-3 py-1.5 rounded-xl bg-white/15 border border-white/20 text-xs font-semibold">
            Kurikulum Merdeka • e-Nilai
          </span>
        </div>

        <div class="grid grid-cols-2 lg:grid-cols-5 gap-3 sm:gap-4">
          <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm">
            <p class="text-xs font-semibold text-slate-500">Jumlah Siswa</p>
            <p id="dashTotalSiswa" class="text-2xl sm:text-3xl font-extrabold text-slate-800 mt-1">6</p>
          </div>
          <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm">
            <p class="text-xs font-semibold text-slate-500">Mata Pelajaran</p>
            <p id="dashTotalMapel" class="text-2xl sm:text-3xl font-extrabold text-edu-700 mt-1">6</p>
          </div>
          <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm">
            <p class="text-xs font-semibold text-slate-500">Total BAB</p>
            <p id="dashTotalBab" class="text-2xl sm:text-3xl font-extrabold text-sky-700 mt-1">7</p>
          </div>
          <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm">
            <p class="text-xs font-semibold text-slate-500">Total TP</p>
            <p id="dashTotalTp" class="text-2xl sm:text-3xl font-extrabold text-indigo-700 mt-1">21</p>
          </div>
          <div class="col-span-2 lg:col-span-1 bg-gradient-to-br from-edu-700 to-edu-800 text-white rounded-2xl p-4 shadow-sm">
            <p class="text-xs font-semibold text-emerald-100">Rata-rata Nilai</p>
            <p id="dashAvgAll" class="text-2xl sm:text-3xl font-extrabold mt-1">81.3</p>
          </div>
        </div>

        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm">
          <h3 class="text-sm font-bold text-slate-800 mb-3">Akses Cepat</h3>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
            <button onclick="navigate('siswa')" class="flex items-center gap-3 p-4 rounded-xl border border-slate-200 hover:border-edu-600 hover:bg-edu-50/50 transition text-left">
              <div class="w-10 h-10 rounded-xl bg-edu-100 text-edu-700 flex items-center justify-center shrink-0">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M18 9v3m0 0v3m0-3h3m-3 0h-3m-2-5a4 4 0 11-8 0 4 4 0 018 0zM3 20a6 6 0 0112 0v1H3v-1z"></path>
                </svg>
              </div>
              <div>
                <p class="font-bold text-sm text-slate-800">A. Data Siswa</p>
                <p class="text-xs text-slate-500">Tambah, edit &amp; kelola siswa</p>
              </div>
            </button>

            <button onclick="navigate('mapel')" class="flex items-center gap-3 p-4 rounded-xl border border-slate-200 hover:border-edu-600 hover:bg-edu-50/50 transition text-left">
              <div class="w-10 h-10 rounded-xl bg-sky-100 text-sky-700 flex items-center justify-center shrink-0">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"></path>
                </svg>
              </div>
              <div>
                <p class="font-bold text-sm text-slate-800">B. Tambah Mapel</p>
                <p class="text-xs text-slate-500">Atur mata pelajaran kelas</p>
              </div>
            </button>

            <button onclick="navigate('penilaian')" class="flex items-center gap-3 p-4 rounded-xl border border-slate-200 hover:border-edu-600 hover:bg-edu-50/50 transition text-left">
              <div class="w-10 h-10 rounded-xl bg-amber-100 text-amber-700 flex items-center justify-center shrink-0">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"></path>
                </svg>
              </div>
              <div>
                <p class="font-bold text-sm text-slate-800">C. Kolom Penilaian</p>
                <p class="text-xs text-slate-500">Input nilai BAB, UTS, UAS &amp; TP</p>
              </div>
            </button>
          </div>
        </div>

        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm">
          <div class="flex items-center justify-between mb-4">
            <h3 class="text-sm font-bold text-slate-800">Rata-rata Nilai per Mata Pelajaran</h3>
            <span class="text-xs text-slate-500">Skala 0 – 100</span>
          </div>
          <div id="dashboardChart" class="space-y-3.5">
          <div>
            <div class="flex justify-between text-xs font-semibold mb-1">
              <span class="text-slate-700">IPAS — <span class="font-normal text-slate-500">Ilmu Pengetahuan Alam dan Sosial</span></span>
              <span class="text-slate-800">80.3</span>
            </div>
            <div class="w-full h-3 bg-slate-100 rounded-full overflow-hidden">
              <div class="h-full bg-sky-600 rounded-full transition-all duration-300" style="width: 80.33%"></div>
            </div>
          </div>
        
          <div>
            <div class="flex justify-between text-xs font-semibold mb-1">
              <span class="text-slate-700">MTK — <span class="font-normal text-slate-500">Matematika</span></span>
              <span class="text-slate-800">79.0</span>
            </div>
            <div class="w-full h-3 bg-slate-100 rounded-full overflow-hidden">
              <div class="h-full bg-sky-600 rounded-full transition-all duration-300" style="width: 79%"></div>
            </div>
          </div>
        
          <div>
            <div class="flex justify-between text-xs font-semibold mb-1">
              <span class="text-slate-700">BINDO — <span class="font-normal text-slate-500">Bahasa Indonesia</span></span>
              <span class="text-slate-800">84.6</span>
            </div>
            <div class="w-full h-3 bg-slate-100 rounded-full overflow-hidden">
              <div class="h-full bg-sky-600 rounded-full transition-all duration-300" style="width: 84.6%"></div>
            </div>
          </div>
        
          <div>
            <div class="flex justify-between text-xs font-semibold mb-1">
              <span class="text-slate-700">PPKN — <span class="font-normal text-slate-500">Pendidikan Pancasila</span></span>
              <span class="text-slate-800">Belum dinilai</span>
            </div>
            <div class="w-full h-3 bg-slate-100 rounded-full overflow-hidden">
              <div class="h-full bg-slate-300 rounded-full transition-all duration-300" style="width: 0%"></div>
            </div>
          </div>
        
          <div>
            <div class="flex justify-between text-xs font-semibold mb-1">
              <span class="text-slate-700">SENI — <span class="font-normal text-slate-500">Seni Rupa</span></span>
              <span class="text-slate-800">Belum dinilai</span>
            </div>
            <div class="w-full h-3 bg-slate-100 rounded-full overflow-hidden">
              <div class="h-full bg-slate-300 rounded-full transition-all duration-300" style="width: 0%"></div>
            </div>
          </div>
        
          <div>
            <div class="flex justify-between text-xs font-semibold mb-1">
              <span class="text-slate-700">KODING — <span class="font-normal text-slate-500">Koding</span></span>
              <span class="text-slate-800">Belum dinilai</span>
            </div>
            <div class="w-full h-3 bg-slate-100 rounded-full overflow-hidden">
              <div class="h-full bg-slate-300 rounded-full transition-all duration-300" style="width: 0%"></div>
            </div>
          </div>
        </div>
        </div>
      </section>

      <!-- 2. DATA SISWA -->
      <section id="view-siswa" class="view-section space-y-5 animate-fade-in hidden">
        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm no-print">
          <div class="flex items-center justify-between mb-4">
            <h3 id="siswaFormTitle" class="text-sm sm:text-base font-bold text-slate-800">Tambah Data Siswa</h3>
            <span id="siswaEditBadge" class="hidden text-xs font-semibold px-2.5 py-1 rounded-full bg-amber-100 text-amber-800">Mode Edit</span>
          </div>
          <form onsubmit="saveStudent(event)" class="grid grid-cols-1 sm:grid-cols-12 gap-3.5 items-end">
            <input type="hidden" id="siswaEditId">
            <div class="sm:col-span-3">
              <label class="block text-xs font-semibold text-slate-700 mb-1">NIS / NISN</label>
              <input id="siswaNis" type="text" required="" placeholder="Contoh: 0123456789" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-edu-600">
            </div>
            <div class="sm:col-span-5">
              <label class="block text-xs font-semibold text-slate-700 mb-1">Nama Lengkap Siswa</label>
              <input id="siswaNama" type="text" required="" placeholder="Contoh: Ahmad Fadil" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-edu-600">
            </div>
            <div class="sm:col-span-2">
              <label class="block text-xs font-semibold text-slate-700 mb-1">L / P</label>
              <select id="siswaJk" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="L">Laki-laki (L)</option>
                <option value="P">Perempuan (P)</option>
              </select>
            </div>
            <div class="sm:col-span-2 flex gap-2">
              <button type="submit" id="siswaSubmitBtn" class="flex-1 px-4 py-2.5 rounded-xl bg-edu-700 hover:bg-edu-800 text-white text-sm font-semibold transition">
                Simpan
              </button>
              <button type="button" id="siswaCancelBtn" onclick="resetStudentForm()" class="hidden px-3 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-sm font-semibold transition">
                Batal
              </button>
            </div>
          </form>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden print-card">
          <div class="p-4 border-b border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-3 no-print">
            <div class="relative flex-1 max-w-sm">
              <input id="searchSiswa" oninput="renderStudents()" type="text" placeholder="Cari nama atau NISN..." class="w-full pl-9 pr-3.5 py-2 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-edu-600">
              <svg class="w-4 h-4 text-slate-400 absolute left-3 top-1/2 -translate-y-1/2" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path>
              </svg>
            </div>
            <span id="siswaCountLabel" class="text-xs font-semibold text-slate-500">5 siswa</span>
          </div>
          <div class="overflow-x-auto table-scroll">
            <table class="w-full text-left border-collapse text-sm">
              <thead>
                <tr class="bg-edu-50 text-edu-900 text-xs uppercase font-bold border-b border-slate-200">
                  <th class="py-3 px-4 text-center w-12">No</th>
                  <th class="py-3 px-4 w-40">NIS / NISN</th>
                  <th class="py-3 px-4">Nama Lengkap Siswa</th>
                  <th class="py-3 px-4 text-center w-24">L / P</th>
                  <th class="py-3 px-4 text-center w-36 no-print">Aksi</th>
                </tr>
              </thead>
              <tbody id="siswaTableBody" class="divide-y divide-slate-200">
        <tr class="hover:bg-slate-50 transition">
          <td class="py-3 px-4 text-center text-slate-500">1</td>
          <td class="py-3 px-4 font-mono text-xs text-slate-600">0145821001</td>
          <td class="py-3 px-4 font-semibold text-slate-800">Ahmad Fadil</td>
          <td class="py-3 px-4 text-center">L</td>
          <td class="py-3 px-4 text-center no-print">
            <div class="inline-flex gap-1.5">
              <button onclick="editStudent('s1')" class="px-2.5 py-1 rounded-lg bg-amber-50 text-amber-700 hover:bg-amber-100 border border-amber-200 text-xs font-semibold">Edit</button>
              <button onclick="deleteStudent('s1')" class="px-2.5 py-1 rounded-lg bg-rose-50 text-rose-700 hover:bg-rose-100 border border-rose-200 text-xs font-semibold">Hapus</button>
            </div>
          </td>
        </tr>
      
        <tr class="hover:bg-slate-50 transition">
          <td class="py-3 px-4 text-center text-slate-500">2</td>
          <td class="py-3 px-4 font-mono text-xs text-slate-600">0145821002</td>
          <td class="py-3 px-4 font-semibold text-slate-800">Siti Nurhaliza</td>
          <td class="py-3 px-4 text-center">P</td>
          <td class="py-3 px-4 text-center no-print">
            <div class="inline-flex gap-1.5">
              <button onclick="editStudent('s2')" class="px-2.5 py-1 rounded-lg bg-amber-50 text-amber-700 hover:bg-amber-100 border border-amber-200 text-xs font-semibold">Edit</button>
              <button onclick="deleteStudent('s2')" class="px-2.5 py-1 rounded-lg bg-rose-50 text-rose-700 hover:bg-rose-100 border border-rose-200 text-xs font-semibold">Hapus</button>
            </div>
          </td>
        </tr>
      
        <tr class="hover:bg-slate-50 transition">
          <td class="py-3 px-4 text-center text-slate-500">3</td>
          <td class="py-3 px-4 font-mono text-xs text-slate-600">0145821003</td>
          <td class="py-3 px-4 font-semibold text-slate-800">La Ode Rizky Pratama</td>
          <td class="py-3 px-4 text-center">L</td>
          <td class="py-3 px-4 text-center no-print">
            <div class="inline-flex gap-1.5">
              <button onclick="editStudent('s3')" class="px-2.5 py-1 rounded-lg bg-amber-50 text-amber-700 hover:bg-amber-100 border border-amber-200 text-xs font-semibold">Edit</button>
              <button onclick="deleteStudent('s3')" class="px-2.5 py-1 rounded-lg bg-rose-50 text-rose-700 hover:bg-rose-100 border border-rose-200 text-xs font-semibold">Hapus</button>
            </div>
          </td>
        </tr>
      
        <tr class="hover:bg-slate-50 transition">
          <td class="py-3 px-4 text-center text-slate-500">4</td>
          <td class="py-3 px-4 font-mono text-xs text-slate-600">0145821004</td>
          <td class="py-3 px-4 font-semibold text-slate-800">Wa Ode Aisyah</td>
          <td class="py-3 px-4 text-center">P</td>
          <td class="py-3 px-4 text-center no-print">
            <div class="inline-flex gap-1.5">
              <button onclick="editStudent('s4')" class="px-2.5 py-1 rounded-lg bg-amber-50 text-amber-700 hover:bg-amber-100 border border-amber-200 text-xs font-semibold">Edit</button>
              <button onclick="deleteStudent('s4')" class="px-2.5 py-1 rounded-lg bg-rose-50 text-rose-700 hover:bg-rose-100 border border-rose-200 text-xs font-semibold">Hapus</button>
            </div>
          </td>
        </tr>
      
        <tr class="hover:bg-slate-50 transition">
          <td class="py-3 px-4 text-center text-slate-500">5</td>
          <td class="py-3 px-4 font-mono text-xs text-slate-600">0145821005</td>
          <td class="py-3 px-4 font-semibold text-slate-800">Muhammad Alif</td>
          <td class="py-3 px-4 text-center">L</td>
          <td class="py-3 px-4 text-center no-print">
            <div class="inline-flex gap-1.5">
              <button onclick="editStudent('s5')" class="px-2.5 py-1 rounded-lg bg-amber-50 text-amber-700 hover:bg-amber-100 border border-amber-200 text-xs font-semibold">Edit</button>
              <button onclick="deleteStudent('s5')" class="px-2.5 py-1 rounded-lg bg-rose-50 text-rose-700 hover:bg-rose-100 border border-rose-200 text-xs font-semibold">Hapus</button>
            </div>
          </td>
        </tr>
      </tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- 2B. ABSENSI HARIAN -->
      <section id="view-absensi" class="view-section hidden space-y-5 animate-fade-in">
        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm no-print">
          <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-4">
            <form onsubmit="addDailyAttendanceDate(event)" class="flex flex-wrap items-end gap-2.5">
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Tambah Tanggal Absensi Harian</label>
                <input id="dailyAbsensiDateInput" type="date" required="" class="px-3.5 py-2 rounded-xl border border-slate-300 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
              </div>
              <button type="submit" class="px-4 py-2 rounded-xl bg-edu-700 hover:bg-edu-800 text-white text-sm font-semibold transition">
                + Tambah Tanggal
              </button>
              <button type="button" onclick="markAllDailyPresent()" class="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-semibold transition">
                Semua Hadir (Tanggal Aktif)
              </button>
            </form>

            <div class="flex flex-wrap items-center gap-2.5">
              <label for="selectDailyDate" class="text-xs font-bold uppercase tracking-wide text-slate-500">Tanggal Fokus:</label>
              <select id="selectDailyDate" onchange="renderDailyAttendance()" class="px-3.5 py-2 rounded-xl border border-slate-300 text-sm font-semibold bg-white text-slate-800 focus:outline-none focus:ring-2 focus:ring-edu-600"></select>
              <button type="button" onclick="exportDailyAttendanceCSV()" class="px-3.5 py-2 rounded-xl bg-sky-600 hover:bg-sky-500 text-white text-sm font-semibold transition">
                Export CSV
              </button>
            </div>
          </div>

          <div class="mt-4 pt-3 border-t border-slate-200 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-600">
            <div class="flex flex-wrap items-center gap-2">
              <span class="px-2 py-0.5 rounded bg-emerald-100 text-emerald-800 font-bold">H</span> Hadir
              <span class="px-2 py-0.5 rounded bg-sky-100 text-sky-800 font-bold">I</span> Izin
              <span class="px-2 py-0.5 rounded bg-amber-100 text-amber-800 font-bold">S</span> Sakit
              <span class="px-2 py-0.5 rounded bg-rose-100 text-rose-800 font-bold">A</span> Alpha
            </div>
            <span id="dailySummaryBadge" class="font-semibold text-edu-800">Rekap: -</span>
          </div>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden print-card">
          <div class="overflow-x-auto table-scroll">
            <table class="w-full text-left border-collapse text-sm">
              <thead id="dailyAbsensiHead"></thead>
              <tbody id="dailyAbsensiBody" class="divide-y divide-slate-200"></tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- 3. TAMBAH & KELOLA MATA PELAJARAN -->
      <section id="view-mapel" class="view-section hidden space-y-5 animate-fade-in">
        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm no-print">
          <div class="flex items-center justify-between mb-4">
            <h3 id="mapelFormTitle" class="text-sm sm:text-base font-bold text-slate-800">Tambah Mata Pelajaran</h3>
            <span id="mapelEditBadge" class="hidden text-xs font-semibold px-2.5 py-1 rounded-full bg-amber-100 text-amber-800">Mode Edit</span>
          </div>
          <form onsubmit="saveMapel(event)" class="grid grid-cols-1 sm:grid-cols-12 gap-3.5 items-end">
            <input type="hidden" id="mapelEditId">
            <div class="sm:col-span-6">
              <label class="block text-xs font-semibold text-slate-700 mb-1">Nama Mata Pelajaran</label>
              <input id="mapelNama" type="text" required="" placeholder="Contoh: Ilmu Pengetahuan Alam dan Sosial" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-edu-600">
            </div>
            <div class="sm:col-span-3">
              <label class="block text-xs font-semibold text-slate-700 mb-1">Singkatan / Kode</label>
              <input id="mapelKode" type="text" required="" placeholder="Contoh: IPAS" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-edu-600">
            </div>
            <div class="sm:col-span-3 flex gap-2">
              <button type="submit" id="mapelSubmitBtn" class="flex-1 px-4 py-2.5 rounded-xl bg-edu-700 hover:bg-edu-800 text-white text-sm font-semibold transition">
                Simpan Mapel
              </button>
              <button type="button" id="mapelCancelBtn" onclick="resetMapelForm()" class="hidden px-3 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-sm font-semibold transition">
                Batal
              </button>
            </div>
          </form>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden print-card">
          <div class="overflow-x-auto table-scroll">
            <table class="w-full text-left border-collapse text-sm">
              <thead>
                <tr class="bg-edu-50 text-edu-900 text-xs uppercase font-bold border-b border-slate-200">
                  <th class="py-3 px-4 text-center w-12">No</th>
                  <th class="py-3 px-4 w-32">Kode</th>
                  <th class="py-3 px-4">Nama Mata Pelajaran</th>
                  <th class="py-3 px-4 text-center w-28">Jumlah BAB</th>
                  <th class="py-3 px-4 text-center w-28">Jumlah TP</th>
                  <th class="py-3 px-4 text-center w-48 no-print">Aksi</th>
                </tr>
              </thead>
              <tbody id="mapelTableBody" class="divide-y divide-slate-200"></tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- 4. KOLOM PENILAIAN MAPEL -->
      <section id="view-penilaian" class="view-section hidden space-y-4 animate-fade-in">
        <div class="bg-white rounded-2xl p-4 sm:p-5 border border-slate-200 shadow-sm flex flex-col md:flex-row md:items-center justify-between gap-3 no-print">
          <div class="flex flex-wrap items-center gap-2.5">
            <label for="selectMapelPenilaian" class="text-xs font-bold uppercase tracking-wide text-slate-500">Pilih Mapel:</label>
            <select id="selectMapelPenilaian" onchange="onChangeMapelPenilaian()" class="px-3.5 py-2 rounded-xl border border-slate-300 text-sm font-semibold bg-white text-slate-800 focus:outline-none focus:ring-2 focus:ring-edu-600 min-w-[200px]"></select>
          </div>

          <div class="flex flex-wrap items-center gap-2">
            <button onclick="openAddBabModal()" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-edu-700 hover:bg-edu-800 text-white text-sm font-semibold transition shadow-sm">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4"></path>
              </svg>
              Tambah BAB
            </button>
            <button onclick="exportPenilaianCSV()" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-sky-600 hover:bg-sky-500 text-white text-sm font-semibold transition">
              Export CSV
            </button>
          </div>
        </div>

        <div id="babTpPanel" class="bg-white rounded-2xl p-4 sm:p-5 border border-slate-200 shadow-sm space-y-3 no-print"></div>

        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden print-card">
          <div class="overflow-x-auto table-scroll">
            <table id="matrixTable" class="w-full text-left border-collapse text-sm">
              <thead id="matrixHead"></thead>
              <tbody id="matrixBody" class="divide-y divide-slate-200"></tbody>
            </table>
          </div>
          <div class="px-4 py-3 bg-slate-50 border-t border-slate-200 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-600 no-print">
            <span>Klik langsung angka pada kolom <strong>TP, UTS, UAS</strong>. Ketercapaian BAB (<strong>T</strong> = Tuntas, <strong>TR</strong> = Tidak Tuntas) otomatis mengikuti KKTP BAB.</span>
            <div class="flex flex-wrap gap-3">
              <span><strong class="text-emerald-700">T</strong> = Tuntas (≥ KKTP)</span>
              <span><strong class="text-rose-700">TR</strong> = Tidak Tuntas (&lt; KKTP)</span>
              <span><strong class="text-slate-700">Rata-rata</strong> = 60% TP + 20% UTS + 20% UAS</span>
            </div>
          </div>
        </div>
      </section>

      <!-- 4B. EKSTRAKURIKULER & DAFTAR HADIR -->
      <section id="view-ekskul" class="view-section space-y-5 animate-fade-in hidden">
        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm no-print">
          <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-4">
            <form onsubmit="addExtracurricular(event)" class="flex flex-wrap items-end gap-2.5 flex-1">
              <div class="flex-1 min-w-[200px]">
                <label class="block text-xs font-semibold text-slate-700 mb-1">Tambah Kegiatan Ekstrakurikuler</label>
                <input id="ekskulNameInput" type="text" required="" placeholder="Contoh: Pramuka, Drum Band, Futsal" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-edu-600">
              </div>
              <button type="submit" class="px-4 py-2 rounded-xl bg-edu-700 hover:bg-edu-800 text-white text-sm font-semibold transition">
                + Tambah Ekskul
              </button>
            </form>

            <form onsubmit="addAttendanceDate(event)" class="flex flex-wrap items-end gap-2.5">
              <div>
                <label class="block text-xs font-semibold text-slate-700 mb-1">Tambah Tanggal Pertemuan</label>
                <input id="ekskulDateInput" type="date" required="" class="px-3.5 py-2 rounded-xl border border-slate-300 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
              </div>
              <button type="submit" class="px-4 py-2 rounded-xl bg-sky-600 hover:bg-sky-500 text-white text-sm font-semibold transition">
                + Tanggal
              </button>
            </form>
          </div>

          <div class="mt-4 pt-4 border-t border-slate-200 flex flex-wrap items-center justify-between gap-3">
            <div class="flex flex-wrap items-center gap-2.5">
              <label for="selectEkskul" class="text-xs font-bold uppercase tracking-wide text-slate-500">Kegiatan Aktif:</label>
              <select id="selectEkskul" onchange="onChangeEkskul()" class="px-3.5 py-2 rounded-xl border border-slate-300 text-sm font-semibold bg-white text-slate-800 focus:outline-none focus:ring-2 focus:ring-edu-600 min-w-[200px]"><option value="ek1" selected="">Pramuka</option><option value="ek3">Futsal</option><option value="ek_1797693560899">TPA</option></select>
              <button type="button" onclick="deleteActiveEkskul()" class="px-3 py-2 rounded-xl bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-200 text-xs font-semibold transition">
                Hapus Ekskul
              </button>
            </div>
            <div class="flex flex-wrap items-center gap-2 text-xs text-slate-600">
              <span class="px-2 py-0.5 rounded bg-emerald-100 text-emerald-800 font-bold">H</span> Hadir
              <span class="px-2 py-0.5 rounded bg-sky-100 text-sky-800 font-bold">I</span> Izin
              <span class="px-2 py-0.5 rounded bg-amber-100 text-amber-800 font-bold">S</span> Sakit
              <span class="px-2 py-0.5 rounded bg-rose-100 text-rose-800 font-bold">A</span> Alpha
            </div>
          </div>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden print-card">
          <div class="overflow-x-auto table-scroll">
            <table class="w-full text-left border-collapse text-sm">
              <thead id="ekskulHead">
        <tr class="bg-edu-700 text-white text-xs uppercase font-bold">
          <th class="py-3 px-3 text-center border border-edu-800 w-10">No</th>
          <th class="py-3 px-4 border border-edu-800 min-w-[190px]">Nama Siswa</th>
      
          <th class="py-2 px-2 text-center border border-edu-800 min-w-[92px]">
            <div class="flex flex-col items-center gap-1">
              <span>2027-01-04</span>
              <button onclick="deleteAttendanceDate('2027-01-04')" class="no-print px-1.5 py-0.5 rounded bg-rose-500/80 hover:bg-rose-600 text-[10px] text-white">Hapus</button>
            </div>
          </th>
        
          <th class="py-2 px-2 text-center border border-edu-800 min-w-[92px]">
            <div class="flex flex-col items-center gap-1">
              <span>2027-01-05</span>
              <button onclick="deleteAttendanceDate('2027-01-05')" class="no-print px-1.5 py-0.5 rounded bg-rose-500/80 hover:bg-rose-600 text-[10px] text-white">Hapus</button>
            </div>
          </th>
        
          <th class="py-3 px-2 text-center border border-edu-800 bg-edu-800 w-12">H</th>
          <th class="py-3 px-2 text-center border border-edu-800 bg-edu-800 w-12">I</th>
          <th class="py-3 px-2 text-center border border-edu-800 bg-edu-800 w-12">S</th>
          <th class="py-3 px-2 text-center border border-edu-800 bg-edu-800 w-12">A</th>
          <th class="py-3 px-3 text-center border border-edu-800 bg-edu-800 w-20">% Hadir</th>
        </tr>
      </thead>
              <tbody id="ekskulBody" class="divide-y divide-slate-200"><tr class="hover:bg-slate-50/70 transition">
          <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">1</td>
          <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">Ahmad Fadil</td>
        
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttendanceStatus('ek1', '2027-01-04', 's1', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="H" selected="">H</option>
                <option value="I">I</option>
                <option value="S">S</option>
                <option value="A">A</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttendanceStatus('ek1', '2027-01-05', 's1', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="H" selected="">H</option>
                <option value="I">I</option>
                <option value="S">S</option>
                <option value="A">A</option>
              </select>
            </td>
          
          <td class="py-2.5 px-2 text-center font-bold text-emerald-700 bg-emerald-50/50 border border-slate-200">2</td>
          <td class="py-2.5 px-2 text-center font-semibold text-sky-700 border border-slate-200">0</td>
          <td class="py-2.5 px-2 text-center font-semibold text-amber-700 border border-slate-200">0</td>
          <td class="py-2.5 px-2 text-center font-semibold text-rose-700 border border-slate-200">0</td>
          <td class="py-2.5 px-3 text-center font-bold text-edu-800 bg-edu-50/50 border border-slate-200">100%</td>
        </tr><tr class="hover:bg-slate-50/70 transition">
          <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">2</td>
          <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">Siti Nurhaliza</td>
        
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttendanceStatus('ek1', '2027-01-04', 's2', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="H" selected="">H</option>
                <option value="I">I</option>
                <option value="S">S</option>
                <option value="A">A</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttendanceStatus('ek1', '2027-01-05', 's2', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="H" selected="">H</option>
                <option value="I">I</option>
                <option value="S">S</option>
                <option value="A">A</option>
              </select>
            </td>
          
          <td class="py-2.5 px-2 text-center font-bold text-emerald-700 bg-emerald-50/50 border border-slate-200">2</td>
          <td class="py-2.5 px-2 text-center font-semibold text-sky-700 border border-slate-200">0</td>
          <td class="py-2.5 px-2 text-center font-semibold text-amber-700 border border-slate-200">0</td>
          <td class="py-2.5 px-2 text-center font-semibold text-rose-700 border border-slate-200">0</td>
          <td class="py-2.5 px-3 text-center font-bold text-edu-800 bg-edu-50/50 border border-slate-200">100%</td>
        </tr><tr class="hover:bg-slate-50/70 transition">
          <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">3</td>
          <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">La Ode Rizky Pratama</td>
        
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttendanceStatus('ek1', '2027-01-04', 's3', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="H" selected="">H</option>
                <option value="I">I</option>
                <option value="S">S</option>
                <option value="A">A</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttendanceStatus('ek1', '2027-01-05', 's3', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="H" selected="">H</option>
                <option value="I">I</option>
                <option value="S">S</option>
                <option value="A">A</option>
              </select>
            </td>
          
          <td class="py-2.5 px-2 text-center font-bold text-emerald-700 bg-emerald-50/50 border border-slate-200">2</td>
          <td class="py-2.5 px-2 text-center font-semibold text-sky-700 border border-slate-200">0</td>
          <td class="py-2.5 px-2 text-center font-semibold text-amber-700 border border-slate-200">0</td>
          <td class="py-2.5 px-2 text-center font-semibold text-rose-700 border border-slate-200">0</td>
          <td class="py-2.5 px-3 text-center font-bold text-edu-800 bg-edu-50/50 border border-slate-200">100%</td>
        </tr><tr class="hover:bg-slate-50/70 transition">
          <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">4</td>
          <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">Wa Ode Aisyah</td>
        
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttendanceStatus('ek1', '2027-01-04', 's4', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="H" selected="">H</option>
                <option value="I">I</option>
                <option value="S">S</option>
                <option value="A">A</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttendanceStatus('ek1', '2027-01-05', 's4', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="H" selected="">H</option>
                <option value="I">I</option>
                <option value="S">S</option>
                <option value="A">A</option>
              </select>
            </td>
          
          <td class="py-2.5 px-2 text-center font-bold text-emerald-700 bg-emerald-50/50 border border-slate-200">2</td>
          <td class="py-2.5 px-2 text-center font-semibold text-sky-700 border border-slate-200">0</td>
          <td class="py-2.5 px-2 text-center font-semibold text-amber-700 border border-slate-200">0</td>
          <td class="py-2.5 px-2 text-center font-semibold text-rose-700 border border-slate-200">0</td>
          <td class="py-2.5 px-3 text-center font-bold text-edu-800 bg-edu-50/50 border border-slate-200">100%</td>
        </tr><tr class="hover:bg-slate-50/70 transition">
          <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">5</td>
          <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">Muhammad Alif</td>
        
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttendanceStatus('ek1', '2027-01-04', 's5', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="H" selected="">H</option>
                <option value="I">I</option>
                <option value="S">S</option>
                <option value="A">A</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttendanceStatus('ek1', '2027-01-05', 's5', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="H" selected="">H</option>
                <option value="I">I</option>
                <option value="S">S</option>
                <option value="A">A</option>
              </select>
            </td>
          
          <td class="py-2.5 px-2 text-center font-bold text-emerald-700 bg-emerald-50/50 border border-slate-200">2</td>
          <td class="py-2.5 px-2 text-center font-semibold text-sky-700 border border-slate-200">0</td>
          <td class="py-2.5 px-2 text-center font-semibold text-amber-700 border border-slate-200">0</td>
          <td class="py-2.5 px-2 text-center font-semibold text-rose-700 border border-slate-200">0</td>
          <td class="py-2.5 px-3 text-center font-bold text-edu-800 bg-edu-50/50 border border-slate-200">100%</td>
        </tr><tr class="hover:bg-slate-50/70 transition">
          <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">6</td>
          <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">WA ODE RAMHAWATI</td>
        
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttendanceStatus('ek1', '2027-01-04', 's_1797693246629', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="H" selected="">H</option>
                <option value="I">I</option>
                <option value="S">S</option>
                <option value="A">A</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttendanceStatus('ek1', '2027-01-05', 's_1797693246629', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="H" selected="">H</option>
                <option value="I">I</option>
                <option value="S">S</option>
                <option value="A">A</option>
              </select>
            </td>
          
          <td class="py-2.5 px-2 text-center font-bold text-emerald-700 bg-emerald-50/50 border border-slate-200">2</td>
          <td class="py-2.5 px-2 text-center font-semibold text-sky-700 border border-slate-200">0</td>
          <td class="py-2.5 px-2 text-center font-semibold text-amber-700 border border-slate-200">0</td>
          <td class="py-2.5 px-2 text-center font-semibold text-rose-700 border border-slate-200">0</td>
          <td class="py-2.5 px-3 text-center font-bold text-edu-800 bg-edu-50/50 border border-slate-200">100%</td>
        </tr></tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- 4C. 7 KEBIASAAN ANAK INDONESIA HEBAT -->
      <section id="view-kebiasaan" class="view-section space-y-5 animate-fade-in hidden">
        <div class="bg-white rounded-2xl p-4 sm:p-5 border border-slate-200 shadow-sm flex flex-col lg:flex-row lg:items-center justify-between gap-3 no-print">
          <div>
            <h3 class="text-sm font-bold text-slate-800">Implementasi 7 Kebiasaan Anak Indonesia Hebat</h3>
            <p class="text-xs text-slate-500">Penilaian menggunakan predikat kata: <strong>Sangat Baik</strong>, <strong>Baik</strong>, <strong>Cukup</strong>, dan <strong>Perlu Bimbingan</strong>. Terhubung dengan pengisian mingguan guru.</p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <button onclick="syncHabitsFromWeekly()" class="px-3.5 py-2 rounded-xl bg-edu-700 hover:bg-edu-800 text-white text-xs font-semibold transition">
              Sinkronkan dari Mingguan
            </button>
            <button onclick="exportHabitsCSV()" class="px-3.5 py-2 rounded-xl bg-sky-600 hover:bg-sky-500 text-white text-xs font-semibold transition">
              Export CSV
            </button>
            <input id="importHabitsInput" type="file" accept=".csv" class="hidden" onchange="importHabitsCSV(event)">
            <button onclick="document.getElementById('importHabitsInput').click()" class="px-3.5 py-2 rounded-xl bg-amber-600 hover:bg-amber-700 text-white text-xs font-semibold transition">
              Import CSV
            </button>
          </div>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden print-card">
          <div class="overflow-x-auto table-scroll">
            <table class="w-full text-left border-collapse text-sm">
              <thead id="kebiasaanHead">
        <tr class="bg-edu-700 text-white text-xs uppercase font-bold">
          <th class="py-3 px-3 text-center border border-edu-800 w-10">No</th>
          <th class="py-3 px-4 border border-edu-800 min-w-[180px]">Nama Siswa</th>
          <th class="py-3 px-2 text-center border border-edu-800 min-w-[125px]">Bangun Pagi</th><th class="py-3 px-2 text-center border border-edu-800 min-w-[125px]">Beribadah</th><th class="py-3 px-2 text-center border border-edu-800 min-w-[125px]">Berolahraga</th><th class="py-3 px-2 text-center border border-edu-800 min-w-[125px]">Makan Sehat &amp; Bergizi</th><th class="py-3 px-2 text-center border border-edu-800 min-w-[125px]">Gemar Belajar</th><th class="py-3 px-2 text-center border border-edu-800 min-w-[125px]">Bermasyarakat</th><th class="py-3 px-2 text-center border border-edu-800 min-w-[125px]">Tidur Cepat</th>
          <th class="py-3 px-3 text-center border border-edu-800 bg-edu-800 min-w-[140px]">Predikat</th>
        </tr>
      </thead>
              <tbody id="kebiasaanBody" class="divide-y divide-slate-200">
          <tr class="hover:bg-slate-50/70 transition">
            <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">1</td>
            <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">Ahmad Fadil</td>
            
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s1', 'bangun_pagi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup" selected="">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s1', 'beribadah', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup" selected="">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s1', 'berolahraga', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup" selected="">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s1', 'makan_sehat', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup" selected="">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s1', 'gemar_belajar', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup" selected="">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s1', 'bermasyarakat', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup" selected="">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s1', 'tidur_cepat', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup" selected="">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td id="hab_pred_s1" class="py-2.5 px-3 text-center border border-slate-200">
              <span class="inline-block px-2.5 py-0.5 rounded-full text-[11px] font-semibold border text-amber-800 bg-amber-100 border-amber-200">Cukup</span>
            </td>
          </tr>
        
          <tr class="hover:bg-slate-50/70 transition">
            <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">2</td>
            <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">Siti Nurhaliza</td>
            
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s2', 'bangun_pagi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik" selected="">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s2', 'beribadah', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik" selected="">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s2', 'berolahraga', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup" selected="">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s2', 'makan_sehat', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup" selected="">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s2', 'gemar_belajar', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup" selected="">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s2', 'bermasyarakat', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan" selected="">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s2', 'tidur_cepat', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup" selected="">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td id="hab_pred_s2" class="py-2.5 px-3 text-center border border-slate-200">
              <span class="inline-block px-2.5 py-0.5 rounded-full text-[11px] font-semibold border text-amber-800 bg-amber-100 border-amber-200">Cukup</span>
            </td>
          </tr>
        
          <tr class="hover:bg-slate-50/70 transition">
            <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">3</td>
            <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">La Ode Rizky Pratama</td>
            
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s3', 'bangun_pagi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s3', 'beribadah', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s3', 'berolahraga', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik" selected="">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s3', 'makan_sehat', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s3', 'gemar_belajar', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup" selected="">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s3', 'bermasyarakat', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s3', 'tidur_cepat', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td id="hab_pred_s3" class="py-2.5 px-3 text-center border border-slate-200">
              <span class="inline-block px-2.5 py-0.5 rounded-full text-[11px] font-semibold border text-sky-800 bg-sky-100 border-sky-200">Baik</span>
            </td>
          </tr>
        
          <tr class="hover:bg-slate-50/70 transition">
            <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">4</td>
            <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">Wa Ode Aisyah</td>
            
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s4', 'bangun_pagi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik" selected="">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s4', 'beribadah', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik" selected="">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s4', 'berolahraga', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik" selected="">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s4', 'makan_sehat', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik" selected="">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s4', 'gemar_belajar', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik" selected="">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s4', 'bermasyarakat', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik" selected="">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s4', 'tidur_cepat', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik" selected="">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td id="hab_pred_s4" class="py-2.5 px-3 text-center border border-slate-200">
              <span class="inline-block px-2.5 py-0.5 rounded-full text-[11px] font-semibold border text-emerald-800 bg-emerald-100 border-emerald-200">Sangat Baik</span>
            </td>
          </tr>
        
          <tr class="hover:bg-slate-50/70 transition">
            <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">5</td>
            <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">Muhammad Alif</td>
            
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s5', 'bangun_pagi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s5', 'beribadah', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik" selected="">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s5', 'berolahraga', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s5', 'makan_sehat', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s5', 'gemar_belajar', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s5', 'bermasyarakat', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s5', 'tidur_cepat', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td id="hab_pred_s5" class="py-2.5 px-3 text-center border border-slate-200">
              <span class="inline-block px-2.5 py-0.5 rounded-full text-[11px] font-semibold border text-sky-800 bg-sky-100 border-sky-200">Baik</span>
            </td>
          </tr>
        
          <tr class="hover:bg-slate-50/70 transition">
            <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">6</td>
            <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">WA ODE RAMHAWATI</td>
            
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s_1797693246629', 'bangun_pagi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s_1797693246629', 'beribadah', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s_1797693246629', 'berolahraga', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s_1797693246629', 'makan_sehat', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s_1797693246629', 'gemar_belajar', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s_1797693246629', 'bermasyarakat', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('s_1797693246629', 'tidur_cepat', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td id="hab_pred_s_1797693246629" class="py-2.5 px-3 text-center border border-slate-200">
              <span class="inline-block px-2.5 py-0.5 rounded-full text-[11px] font-semibold border text-sky-800 bg-sky-100 border-sky-200">Baik</span>
            </td>
          </tr>
        </tbody>
            </table>
          </div>
        </div>

        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-4">
          <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-3 no-print">
            <div>
              <h4 class="text-sm font-bold text-slate-800">Format Pengisian Kegiatan Mingguan oleh Guru</h4>
              <p class="text-xs text-slate-500">Catat evaluasi mingguan per siswa; otomatis terhubung dan dapat disinkronkan ke lembar penilaian.</p>
            </div>
            <div class="flex flex-wrap items-center gap-2">
              <label for="selectHabitWeek" class="text-xs font-bold text-slate-600">Minggu Ke-:</label>
              <select id="selectHabitWeek" onchange="renderWeeklyHabits()" class="px-3 py-1.5 rounded-xl border border-slate-300 text-xs font-bold bg-white">
                <option value="1">Minggu 1</option>
                <option value="2">Minggu 2</option>
                <option value="3">Minggu 3</option>
                <option value="4">Minggu 4</option>
                <option value="5">Minggu 5</option>
                <option value="6">Minggu 6</option>
              </select>
            </div>
          </div>

          <div class="overflow-x-auto table-scroll border border-slate-200 rounded-xl">
            <table class="w-full text-left border-collapse text-sm">
              <thead id="weeklyHabitsHead">
        <tr class="bg-slate-100 text-slate-700 text-xs uppercase font-bold">
          <th class="py-2.5 px-3 text-center w-12">No</th>
          <th class="py-2.5 px-4 min-w-[180px]">Nama Siswa</th>
          <th class="py-2.5 px-3 w-44">Capaian Mingguan</th>
          <th class="py-2.5 px-3">Catatan / Evaluasi Mingguan Guru</th>
        </tr>
      </thead>
              <tbody id="weeklyHabitsBody" class="divide-y divide-slate-200">
          <tr>
            <td class="py-2 px-3 text-center text-slate-500">1</td>
            <td class="py-2 px-4 font-semibold text-slate-800">Ahmad Fadil</td>
            <td class="py-2 px-3">
              <select onchange="setWeeklyHabit('1', 's1', 'rating', this.value)" class="print-clean-input px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs font-semibold bg-white">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
            <td class="py-2 px-3">
              <input type="text" value="perlu peningkatan dalam beribadah" oninput="setWeeklyHabit('1', 's1', 'note', this.value)" placeholder="Catatan kegiatan mingguan..." class="print-clean-input w-full px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs">
            </td>
          </tr>
        
          <tr>
            <td class="py-2 px-3 text-center text-slate-500">2</td>
            <td class="py-2 px-4 font-semibold text-slate-800">Siti Nurhaliza</td>
            <td class="py-2 px-3">
              <select onchange="setWeeklyHabit('1', 's2', 'rating', this.value)" class="print-clean-input px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs font-semibold bg-white">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
            <td class="py-2 px-3">
              <input type="text" value="" oninput="setWeeklyHabit('1', 's2', 'note', this.value)" placeholder="Catatan kegiatan mingguan..." class="print-clean-input w-full px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs">
            </td>
          </tr>
        
          <tr>
            <td class="py-2 px-3 text-center text-slate-500">3</td>
            <td class="py-2 px-4 font-semibold text-slate-800">La Ode Rizky Pratama</td>
            <td class="py-2 px-3">
              <select onchange="setWeeklyHabit('1', 's3', 'rating', this.value)" class="print-clean-input px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs font-semibold bg-white">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
            <td class="py-2 px-3">
              <input type="text" value="" oninput="setWeeklyHabit('1', 's3', 'note', this.value)" placeholder="Catatan kegiatan mingguan..." class="print-clean-input w-full px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs">
            </td>
          </tr>
        
          <tr>
            <td class="py-2 px-3 text-center text-slate-500">4</td>
            <td class="py-2 px-4 font-semibold text-slate-800">Wa Ode Aisyah</td>
            <td class="py-2 px-3">
              <select onchange="setWeeklyHabit('1', 's4', 'rating', this.value)" class="print-clean-input px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs font-semibold bg-white">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
            <td class="py-2 px-3">
              <input type="text" value="" oninput="setWeeklyHabit('1', 's4', 'note', this.value)" placeholder="Catatan kegiatan mingguan..." class="print-clean-input w-full px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs">
            </td>
          </tr>
        
          <tr>
            <td class="py-2 px-3 text-center text-slate-500">5</td>
            <td class="py-2 px-4 font-semibold text-slate-800">Muhammad Alif</td>
            <td class="py-2 px-3">
              <select onchange="setWeeklyHabit('1', 's5', 'rating', this.value)" class="print-clean-input px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs font-semibold bg-white">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
            <td class="py-2 px-3">
              <input type="text" value="" oninput="setWeeklyHabit('1', 's5', 'note', this.value)" placeholder="Catatan kegiatan mingguan..." class="print-clean-input w-full px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs">
            </td>
          </tr>
        
          <tr>
            <td class="py-2 px-3 text-center text-slate-500">6</td>
            <td class="py-2 px-4 font-semibold text-slate-800">WA ODE RAMHAWATI</td>
            <td class="py-2 px-3">
              <select onchange="setWeeklyHabit('1', 's_1797693246629', 'rating', this.value)" class="print-clean-input px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs font-semibold bg-white">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
            <td class="py-2 px-3">
              <input type="text" value="" oninput="setWeeklyHabit('1', 's_1797693246629', 'note', this.value)" placeholder="Catatan kegiatan mingguan..." class="print-clean-input w-full px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs">
            </td>
          </tr>
        </tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- 4D. PENILAIAN SIKAP (8 PROFIL LULUSAN + DESKRIPSI OTOMATIS + PRINT PER SISWA) -->
      <section id="view-sikap" class="view-section space-y-5 animate-fade-in">
        <div class="bg-white rounded-2xl p-4 sm:p-5 border border-slate-200 shadow-sm flex flex-col lg:flex-row lg:items-center justify-between gap-3 no-print">
          <div>
            <h3 class="text-sm font-bold text-slate-800">Penilaian Sikap / Karakter (8 Dimensi Profil Lulusan)</h3>
            <p class="text-xs text-slate-500">Pilih predikat (SB, BSH, MB, PB) per dimensi Profil Lulusan. Deskripsi sikap otomatis terisi &amp; dapat dicetak per siswa.</p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <select id="selectPrintStudentSikap" class="px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white text-slate-800"><option value="s1" selected="">Ahmad Fadil</option><option value="s2">Siti Nurhaliza</option><option value="s3">La Ode Rizky Pratama</option><option value="s4">Wa Ode Aisyah</option><option value="s5">Muhammad Alif</option><option value="s_1797693246629">WA ODE RAMHAWATI</option></select>
            <button onclick="printSingleStudentAttitude()" class="px-3.5 py-2 rounded-xl bg-edu-700 hover:bg-edu-800 text-white text-xs font-semibold transition">
              Print Lembar Siswa Terpilih
            </button>
            <button onclick="printAllStudentsAttitude()" class="px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-900 text-white text-xs font-semibold transition">
              Print Semua Siswa
            </button>
          </div>
        </div>

        <div class="flex flex-wrap items-center gap-2 text-xs no-print">
          <span class="px-2 py-0.5 rounded bg-emerald-100 text-emerald-800 font-semibold">SB: Sangat Berkembang</span>
          <span class="px-2 py-0.5 rounded bg-sky-100 text-sky-800 font-semibold">BSH: Berkembang Sesuai Harapan</span>
          <span class="px-2 py-0.5 rounded bg-amber-100 text-amber-800 font-semibold">MB: Mulai Berkembang</span>
          <span class="px-2 py-0.5 rounded bg-rose-100 text-rose-800 font-semibold">PB: Perlu Bimbingan</span>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden print-card no-print">
          <div class="overflow-x-auto table-scroll">
            <table class="w-full text-left border-collapse text-sm">
              <thead id="sikapHead">
        <tr class="bg-edu-700 text-white text-xs uppercase font-bold">
          <th class="py-3 px-3 text-center border border-edu-800 w-10">No</th>
          <th class="py-3 px-4 border border-edu-800 min-w-[170px]">Nama Siswa</th>
          <th class="py-3 px-2 text-center border border-edu-800 min-w-[105px]">Keimanan &amp; Ketakwaan</th><th class="py-3 px-2 text-center border border-edu-800 min-w-[105px]">Kewargaan</th><th class="py-3 px-2 text-center border border-edu-800 min-w-[105px]">Penalaran Kritis</th><th class="py-3 px-2 text-center border border-edu-800 min-w-[105px]">Kreativitas</th><th class="py-3 px-2 text-center border border-edu-800 min-w-[105px]">Kolaborasi</th><th class="py-3 px-2 text-center border border-edu-800 min-w-[105px]">Kemandirian</th><th class="py-3 px-2 text-center border border-edu-800 min-w-[105px]">Kesehatan</th><th class="py-3 px-2 text-center border border-edu-800 min-w-[105px]">Komunikasi</th>
          <th class="py-3 px-3 border border-edu-800 bg-edu-800 min-w-[260px]">Deskripsi Sikap Otomatis</th>
          <th class="py-3 px-2 text-center border border-edu-800 bg-edu-800 w-24 no-print">Print</th>
        </tr>
      </thead>
              <tbody id="sikapBody" class="divide-y divide-slate-200">
          <tr class="hover:bg-slate-50/70 transition">
            <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">1</td>
            <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">Ahmad Fadil</td>
            
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s1', 'keimanan_ketakwaan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB" selected="">SB</option>
                <option value="BSH">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s1', 'kewargaan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB" selected="">SB</option>
                <option value="BSH">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s1', 'penalaran_kritis', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB" selected="">SB</option>
                <option value="BSH">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s1', 'kreativitas', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH" selected="">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s1', 'kolaborasi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB" selected="">SB</option>
                <option value="BSH">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s1', 'kemandirian', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH" selected="">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s1', 'kesehatan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH" selected="">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s1', 'komunikasi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB" selected="">SB</option>
                <option value="BSH">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td id="sikap_desc_s1" class="py-2 px-3 text-xs text-slate-700 border border-slate-200 bg-slate-50/60">Ahmad Fadil sangat berkembang pada dimensi Keimanan &amp; Ketakwaan, Kewargaan, Penalaran Kritis, Kolaborasi, Komunikasi; berkembang sesuai harapan pada Kreativitas, Kemandirian, Kesehatan.</td>
            <td class="py-2 px-2 text-center border border-slate-200 no-print">
              <button onclick="printSingleStudentAttitude('s1')" class="px-2.5 py-1 rounded-lg bg-edu-50 hover:bg-edu-100 text-edu-800 border border-edu-200 text-xs font-semibold">Print</button>
            </td>
          </tr>
        
          <tr class="hover:bg-slate-50/70 transition">
            <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">2</td>
            <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">Siti Nurhaliza</td>
            
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s2', 'keimanan_ketakwaan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB" selected="">SB</option>
                <option value="BSH">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s2', 'kewargaan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB" selected="">SB</option>
                <option value="BSH">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s2', 'penalaran_kritis', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH" selected="">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s2', 'kreativitas', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB" selected="">SB</option>
                <option value="BSH">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s2', 'kolaborasi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB" selected="">SB</option>
                <option value="BSH">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s2', 'kemandirian', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH" selected="">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s2', 'kesehatan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH" selected="">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s2', 'komunikasi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB" selected="">SB</option>
                <option value="BSH">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td id="sikap_desc_s2" class="py-2 px-3 text-xs text-slate-700 border border-slate-200 bg-slate-50/60">Siti Nurhaliza sangat berkembang pada dimensi Keimanan &amp; Ketakwaan, Kewargaan, Kreativitas, Kolaborasi, Komunikasi; berkembang sesuai harapan pada Penalaran Kritis, Kemandirian, Kesehatan.</td>
            <td class="py-2 px-2 text-center border border-slate-200 no-print">
              <button onclick="printSingleStudentAttitude('s2')" class="px-2.5 py-1 rounded-lg bg-edu-50 hover:bg-edu-100 text-edu-800 border border-edu-200 text-xs font-semibold">Print</button>
            </td>
          </tr>
        
          <tr class="hover:bg-slate-50/70 transition">
            <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">3</td>
            <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">La Ode Rizky Pratama</td>
            
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s3', 'keimanan_ketakwaan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH" selected="">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s3', 'kewargaan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH" selected="">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s3', 'penalaran_kritis', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH">BSH</option>
                <option value="MB" selected="">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s3', 'kreativitas', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH" selected="">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s3', 'kolaborasi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH" selected="">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s3', 'kemandirian', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH">BSH</option>
                <option value="MB" selected="">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s3', 'kesehatan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH">BSH</option>
                <option value="MB" selected="">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s3', 'komunikasi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH" selected="">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td id="sikap_desc_s3" class="py-2 px-3 text-xs text-slate-700 border border-slate-200 bg-slate-50/60">La Ode Rizky Pratama berkembang sesuai harapan pada Keimanan &amp; Ketakwaan, Kewargaan, Kreativitas, Kolaborasi, Komunikasi; mulai berkembang pada Penalaran Kritis, Kemandirian, Kesehatan.</td>
            <td class="py-2 px-2 text-center border border-slate-200 no-print">
              <button onclick="printSingleStudentAttitude('s3')" class="px-2.5 py-1 rounded-lg bg-edu-50 hover:bg-edu-100 text-edu-800 border border-edu-200 text-xs font-semibold">Print</button>
            </td>
          </tr>
        
          <tr class="hover:bg-slate-50/70 transition">
            <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">4</td>
            <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">Wa Ode Aisyah</td>
            
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s4', 'keimanan_ketakwaan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH">BSH</option>
                <option value="MB">MB</option>
                <option value="PB" selected="">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s4', 'kewargaan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB" selected="">SB</option>
                <option value="BSH">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s4', 'penalaran_kritis', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB" selected="">SB</option>
                <option value="BSH">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s4', 'kreativitas', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB" selected="">SB</option>
                <option value="BSH">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s4', 'kolaborasi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB" selected="">SB</option>
                <option value="BSH">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s4', 'kemandirian', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB" selected="">SB</option>
                <option value="BSH">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s4', 'kesehatan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH">BSH</option>
                <option value="MB">MB</option>
                <option value="PB" selected="">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s4', 'komunikasi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB" selected="">SB</option>
                <option value="BSH">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td id="sikap_desc_s4" class="py-2 px-3 text-xs text-slate-700 border border-slate-200 bg-slate-50/60">Wa Ode Aisyah sangat berkembang pada dimensi Kewargaan, Penalaran Kritis, Kreativitas, Kolaborasi, Kemandirian, Komunikasi; perlu bimbingan pada Keimanan &amp; Ketakwaan, Kesehatan.</td>
            <td class="py-2 px-2 text-center border border-slate-200 no-print">
              <button onclick="printSingleStudentAttitude('s4')" class="px-2.5 py-1 rounded-lg bg-edu-50 hover:bg-edu-100 text-edu-800 border border-edu-200 text-xs font-semibold">Print</button>
            </td>
          </tr>
        
          <tr class="hover:bg-slate-50/70 transition">
            <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">5</td>
            <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">Muhammad Alif</td>
            
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s5', 'keimanan_ketakwaan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH" selected="">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s5', 'kewargaan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB" selected="">SB</option>
                <option value="BSH">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s5', 'penalaran_kritis', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH" selected="">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s5', 'kreativitas', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH" selected="">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s5', 'kolaborasi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB" selected="">SB</option>
                <option value="BSH">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s5', 'kemandirian', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH" selected="">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s5', 'kesehatan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH" selected="">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s5', 'komunikasi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB" selected="">SB</option>
                <option value="BSH">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td id="sikap_desc_s5" class="py-2 px-3 text-xs text-slate-700 border border-slate-200 bg-slate-50/60">Muhammad Alif sangat berkembang pada dimensi Kewargaan, Kolaborasi, Komunikasi; berkembang sesuai harapan pada Keimanan &amp; Ketakwaan, Penalaran Kritis, Kreativitas, Kemandirian, Kesehatan.</td>
            <td class="py-2 px-2 text-center border border-slate-200 no-print">
              <button onclick="printSingleStudentAttitude('s5')" class="px-2.5 py-1 rounded-lg bg-edu-50 hover:bg-edu-100 text-edu-800 border border-edu-200 text-xs font-semibold">Print</button>
            </td>
          </tr>
        
          <tr class="hover:bg-slate-50/70 transition">
            <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">6</td>
            <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">WA ODE RAMHAWATI</td>
            
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s_1797693246629', 'keimanan_ketakwaan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH" selected="">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s_1797693246629', 'kewargaan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH" selected="">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s_1797693246629', 'penalaran_kritis', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH" selected="">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s_1797693246629', 'kreativitas', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH" selected="">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s_1797693246629', 'kolaborasi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH" selected="">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s_1797693246629', 'kemandirian', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH" selected="">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s_1797693246629', 'kesehatan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH" selected="">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('s_1797693246629', 'komunikasi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB">SB</option>
                <option value="BSH" selected="">BSH</option>
                <option value="MB">MB</option>
                <option value="PB">PB</option>
              </select>
            </td>
          
            <td id="sikap_desc_s_1797693246629" class="py-2 px-3 text-xs text-slate-700 border border-slate-200 bg-slate-50/60">WA ODE RAMHAWATI berkembang sesuai harapan pada Keimanan &amp; Ketakwaan, Kewargaan, Penalaran Kritis, Kreativitas, Kolaborasi, Kemandirian, Kesehatan, Komunikasi.</td>
            <td class="py-2 px-2 text-center border border-slate-200 no-print">
              <button onclick="printSingleStudentAttitude('s_1797693246629')" class="px-2.5 py-1 rounded-lg bg-edu-50 hover:bg-edu-100 text-edu-800 border border-edu-200 text-xs font-semibold">Print</button>
            </td>
          </tr>
        </tbody>
            </table>
          </div>
        </div>

        <!-- Area Cetak Lembar Penilaian Sikap per Siswa -->
        <div id="sikapPrintContainer" class="print-only space-y-6">
          <div class="student-print-sheet border border-slate-700 rounded-lg p-4 bg-white">
            <div class="flex justify-between items-start border-b border-slate-400 pb-2 mb-3 text-xs">
              <div>
                <p class="font-bold uppercase">Lembar Penilaian Sikap Siswa (8 Dimensi Profil Lulusan)</p>
                <p>Nama Siswa: <strong>Ahmad Fadil</strong> • NIS/NISN: <strong>0145821001</strong> • L/P: <strong>L</strong></p>
              </div>
              <div class="text-right">
                <p>Kelas 5 • Sem 2 (genap)</p>
                <p>TA 2026/2027</p>
              </div>
            </div>

            <table class="w-full text-xs border-collapse mb-3">
              <thead>
                <tr class="bg-emerald-50">
                  <th class="w-10 text-center">No</th>
                  <th>Dimensi Profil Lulusan</th>
                  <th class="w-24 text-center">Predikat</th>
                </tr>
              </thead>
              <tbody>
                
                  <tr>
                    <td class="text-center">1</td>
                    <td>Keimanan &amp; Ketakwaan</td>
                    <td class="text-center font-bold">SB</td>
                  </tr>
                
                  <tr>
                    <td class="text-center">2</td>
                    <td>Kewargaan</td>
                    <td class="text-center font-bold">SB</td>
                  </tr>
                
                  <tr>
                    <td class="text-center">3</td>
                    <td>Penalaran Kritis</td>
                    <td class="text-center font-bold">SB</td>
                  </tr>
                
                  <tr>
                    <td class="text-center">4</td>
                    <td>Kreativitas</td>
                    <td class="text-center font-bold">BSH</td>
                  </tr>
                
                  <tr>
                    <td class="text-center">5</td>
                    <td>Kolaborasi</td>
                    <td class="text-center font-bold">SB</td>
                  </tr>
                
                  <tr>
                    <td class="text-center">6</td>
                    <td>Kemandirian</td>
                    <td class="text-center font-bold">BSH</td>
                  </tr>
                
                  <tr>
                    <td class="text-center">7</td>
                    <td>Kesehatan</td>
                    <td class="text-center font-bold">BSH</td>
                  </tr>
                
                  <tr>
                    <td class="text-center">8</td>
                    <td>Komunikasi</td>
                    <td class="text-center font-bold">SB</td>
                  </tr>
                
              </tbody>
            </table>

            <div class="p-2.5 bg-slate-50 border border-slate-300 rounded text-xs mb-3">
              <p class="font-bold">Deskripsi Sikap Otomatis:</p>
              <p class="mt-0.5">Ahmad Fadil sangat berkembang pada dimensi Keimanan &amp; Ketakwaan, Kewargaan, Penalaran Kritis, Kolaborasi, Komunikasi; berkembang sesuai harapan pada Kreativitas, Kemandirian, Kesehatan.</p>
            </div>

            
              <div class="text-xs">
                <p class="font-bold mb-1">Catatan Kejadian / Perilaku Terkait:</p>
                <ul class="list-disc pl-5 space-y-0.5">
                  <li>[2026-12-17] peduli dengan teman</li><li>[2026-12-17] terlambat datang kesekolah</li>
                </ul>
              </div>
            
          </div>
        </div>

        <!-- Format Catatan Harian Guru -->
        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-4 no-print">
          <h4 class="text-sm font-bold text-slate-800">Catatan Harian Guru (Terhubung ke Penilaian Sikap)</h4>
          <form onsubmit="addAttitudeJournal(event)" class="grid grid-cols-1 sm:grid-cols-12 gap-3 items-end">
            <div class="sm:col-span-2">
              <label class="block text-xs font-semibold text-slate-700 mb-1">Tanggal</label>
              <input id="journalDate" type="date" required="" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white">
            </div>
            <div class="sm:col-span-3">
              <label class="block text-xs font-semibold text-slate-700 mb-1">Siswa</label>
              <select id="journalStudent" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white"><option value="s1">Ahmad Fadil</option><option value="s2">Siti Nurhaliza</option><option value="s3">La Ode Rizky Pratama</option><option value="s4">Wa Ode Aisyah</option><option value="s5">Muhammad Alif</option><option value="s_1797693246629">WA ODE RAMHAWATI</option></select>
            </div>
            <div class="sm:col-span-2">
              <label class="block text-xs font-semibold text-slate-700 mb-1">Dimensi Profil Lulusan</label>
              <select id="journalAspect" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm bg-white"><option value="keimanan_ketakwaan">Keimanan &amp; Ketakwaan</option><option value="kewargaan">Kewargaan</option><option value="penalaran_kritis">Penalaran Kritis</option><option value="kreativitas">Kreativitas</option><option value="kolaborasi">Kolaborasi</option><option value="kemandirian">Kemandirian</option><option value="kesehatan">Kesehatan</option><option value="komunikasi">Komunikasi</option></select>
            </div>
            <div class="sm:col-span-3">
              <label class="block text-xs font-semibold text-slate-700 mb-1">Catatan Kejadian / Perilaku</label>
              <input id="journalNote" type="text" required="" placeholder="Contoh: Membantu teman merapikan buku" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-sm">
            </div>
            <div class="sm:col-span-2">
              <button type="submit" class="w-full px-4 py-2 rounded-xl bg-edu-700 hover:bg-edu-800 text-white text-sm font-semibold transition">+ Catat</button>
            </div>
          </form>

          <div class="overflow-x-auto table-scroll border border-slate-200 rounded-xl">
            <table class="w-full text-left border-collapse text-sm">
              <thead>
                <tr class="bg-slate-100 text-slate-700 text-xs uppercase font-bold">
                  <th class="py-2.5 px-3 w-28">Tanggal</th>
                  <th class="py-2.5 px-3 w-48">Nama Siswa</th>
                  <th class="py-2.5 px-3 w-44">Dimensi</th>
                  <th class="py-2.5 px-3">Catatan Harian</th>
                  <th class="py-2.5 px-3 text-center w-20">Aksi</th>
                </tr>
              </thead>
              <tbody id="attitudeJournalBody" class="divide-y divide-slate-200">
          <tr>
            <td class="py-2 px-3 font-mono text-xs text-slate-600">2026-12-17</td>
            <td class="py-2 px-3 font-semibold text-slate-800">Ahmad Fadil</td>
            <td class="py-2 px-3 text-xs font-semibold text-edu-800">gotong_royong</td>
            <td class="py-2 px-3 text-xs text-slate-700">peduli dengan teman</td>
            <td class="py-2 px-3 text-center">
              <button onclick="deleteAttitudeJournal('aj_1797688249759')" class="px-2 py-1 rounded bg-rose-50 text-rose-700 hover:bg-rose-100 text-xs font-semibold">Hapus</button>
            </td>
          </tr>
        
          <tr>
            <td class="py-2 px-3 font-mono text-xs text-slate-600">2026-12-17</td>
            <td class="py-2 px-3 font-semibold text-slate-800">Ahmad Fadil</td>
            <td class="py-2 px-3 text-xs font-semibold text-edu-800">kedisiplinan</td>
            <td class="py-2 px-3 text-xs text-slate-700">terlambat datang kesekolah</td>
            <td class="py-2 px-3 text-center">
              <button onclick="deleteAttitudeJournal('aj_1797688219423')" class="px-2 py-1 rounded bg-rose-50 text-rose-700 hover:bg-rose-100 text-xs font-semibold">Hapus</button>
            </td>
          </tr>
        
          <tr>
            <td class="py-2 px-3 font-mono text-xs text-slate-600">2026-12-21</td>
            <td class="py-2 px-3 font-semibold text-slate-800">Siti Nurhaliza</td>
            <td class="py-2 px-3 text-xs font-semibold text-edu-800">iman_takwa</td>
            <td class="py-2 px-3 text-xs text-slate-700">mengembalikan barang yang di pinjam teman</td>
            <td class="py-2 px-3 text-center">
              <button onclick="deleteAttitudeJournal('aj_1797684078893')" class="px-2 py-1 rounded bg-rose-50 text-rose-700 hover:bg-rose-100 text-xs font-semibold">Hapus</button>
            </td>
          </tr>
        </tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- 4D-2. PRINT SIKAP & 7 KIH (1 LEMBAR PER SISWA + WORD & PDF) -->
      <section id="view-print_sikap_kih" class="view-section space-y-5 animate-fade-in hidden">
        <div class="bg-white rounded-2xl p-4 sm:p-5 border border-slate-200 shadow-sm flex flex-col lg:flex-row lg:items-center justify-between gap-3 no-print">
          <div>
            <h3 class="text-sm font-bold text-slate-800">Print Sikap &amp; 7 Kebiasaan Hebat (1 Lembar per Siswa)</h3>
            <p class="text-xs text-slate-500">Lembar Penilaian Sikap (8 Dimensi Profil Lulusan) dan 7 Kebiasaan Anak Indonesia Hebat disatukan dalam 1 lembar (Margin 2 cm).</p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <select id="selectPrintStudentSikapKih" onchange="renderPrintSikapKihPreview()" class="px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white text-slate-800"><option value="__ALL__">Semua Siswa (1 Lembar/Siswa)</option><option value="s1">Ahmad Fadil</option><option value="s2">Siti Nurhaliza</option><option value="s3">La Ode Rizky Pratama</option><option value="s4">Wa Ode Aisyah</option><option value="s5">Muhammad Alif</option><option value="s_1797693246629">WA ODE RAMHAWATI</option></select>
            <button onclick="printSingleSikapKih1Sheet()" class="px-3.5 py-2 rounded-xl bg-edu-700 hover:bg-edu-800 text-white text-xs font-semibold transition">
              Print 1 Lembar Siswa (PDF)
            </button>
            <button onclick="printAllSikapKih1Sheet()" class="px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-900 text-white text-xs font-semibold transition">
              Print Semua Siswa (PDF)
            </button>
            <button onclick="exportSikapKihWord()" class="px-3.5 py-2 rounded-xl bg-sky-700 hover:bg-sky-800 text-white text-xs font-semibold transition">
              Export Word (.doc)
            </button>
          </div>
        </div>

        <div id="sikapKihPreviewContainer" class="space-y-6">
        <div class="student-print-sheet border border-slate-700 rounded-xl p-4 bg-white">
          <div class="flex justify-between items-start border-b border-slate-400 pb-2 mb-3 text-xs">
            <div>
              <p class="font-bold uppercase text-edu-900">Lembar Penilaian Sikap &amp; 7 Kebiasaan Anak Indonesia Hebat</p>
              <p>No: <strong>1</strong> • Nama Siswa: <strong>Ahmad Fadil</strong> • NIS/NISN: <strong>0145821001</strong> • L/P: <strong>L</strong></p>
            </div>
            <div class="text-right">
              <p>Kelas 5 • Sem 2 (genap)</p>
              <p>TA 2026/2027</p>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-3 mb-3">
            <div>
              <p class="text-[11px] font-bold uppercase text-slate-800 mb-1">A. Penilaian Sikap (8 Dimensi Profil Lulusan)</p>
              <table class="w-full text-xs border-collapse">
                <thead>
                  <tr class="bg-emerald-50">
                    <th class="w-8 text-center">No</th>
                    <th>Dimensi Profil Lulusan</th>
                    <th class="w-16 text-center">Predikat</th>
                  </tr>
                </thead>
                <tbody>
                  
                    <tr>
                      <td class="text-center">1</td>
                      <td>Keimanan &amp; Ketakwaan</td>
                      <td class="text-center font-bold">SB</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">2</td>
                      <td>Kewargaan</td>
                      <td class="text-center font-bold">SB</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">3</td>
                      <td>Penalaran Kritis</td>
                      <td class="text-center font-bold">SB</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">4</td>
                      <td>Kreativitas</td>
                      <td class="text-center font-bold">BSH</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">5</td>
                      <td>Kolaborasi</td>
                      <td class="text-center font-bold">SB</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">6</td>
                      <td>Kemandirian</td>
                      <td class="text-center font-bold">BSH</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">7</td>
                      <td>Kesehatan</td>
                      <td class="text-center font-bold">BSH</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">8</td>
                      <td>Komunikasi</td>
                      <td class="text-center font-bold">SB</td>
                    </tr>
                  
                </tbody>
              </table>
            </div>

            <div>
              <p class="text-[11px] font-bold uppercase text-slate-800 mb-1">B. 7 Kebiasaan Anak Indonesia Hebat</p>
              <table class="w-full text-xs border-collapse">
                <thead>
                  <tr class="bg-emerald-50">
                    <th class="w-8 text-center">No</th>
                    <th>Kebiasaan</th>
                    <th class="w-28 text-center">Capaian</th>
                  </tr>
                </thead>
                <tbody>
                  
                    <tr>
                      <td class="text-center">1</td>
                      <td>Bangun Pagi</td>
                      <td class="text-center font-semibold">Cukup</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">2</td>
                      <td>Beribadah</td>
                      <td class="text-center font-semibold">Cukup</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">3</td>
                      <td>Berolahraga</td>
                      <td class="text-center font-semibold">Cukup</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">4</td>
                      <td>Makan Sehat &amp; Bergizi</td>
                      <td class="text-center font-semibold">Cukup</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">5</td>
                      <td>Gemar Belajar</td>
                      <td class="text-center font-semibold">Cukup</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">6</td>
                      <td>Bermasyarakat</td>
                      <td class="text-center font-semibold">Cukup</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">7</td>
                      <td>Tidur Cepat</td>
                      <td class="text-center font-semibold">Cukup</td>
                    </tr>
                  
                  <tr>
                    <td colspan="2" class="font-bold text-right">Predikat Keseluruhan</td>
                    <td class="text-center font-bold text-edu-800">Cukup</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>

          <div class="p-2.5 bg-slate-50 border border-slate-300 rounded text-xs mb-2.5">
            <p class="font-bold">Deskripsi Sikap Otomatis:</p>
            <p class="mt-0.5">Ahmad Fadil sangat berkembang pada dimensi Keimanan &amp; Ketakwaan, Kewargaan, Penalaran Kritis, Kolaborasi, Komunikasi; berkembang sesuai harapan pada Kreativitas, Kemandirian, Kesehatan.</p>
          </div>

          
            <div class="text-xs mb-3">
              <p class="font-bold mb-0.5">Catatan Kejadian / Perilaku Terkait:</p>
              <ul class="list-disc pl-5 space-y-0.5">
                <li>[2026-12-17] peduli dengan teman</li><li>[2026-12-17] terlambat datang kesekolah</li>
              </ul>
            </div>
          

          <div class="grid grid-cols-2 gap-6 text-center text-[11px] pt-2">
            <div>
              <p>Mengetahui, Kepala Sekolah</p>
              <div class="h-10"></div>
              <p class="font-bold underline">Ilmiati, S.Pd.</p>
            </div>
            <div>
              <p>Guru Kelas 5</p>
              <div class="h-10"></div>
              <p class="font-bold underline">Isrum Sornanto, S.Pd.</p>
            </div>
          </div>
        </div>
      
        <div class="student-print-sheet border border-slate-700 rounded-xl p-4 bg-white">
          <div class="flex justify-between items-start border-b border-slate-400 pb-2 mb-3 text-xs">
            <div>
              <p class="font-bold uppercase text-edu-900">Lembar Penilaian Sikap &amp; 7 Kebiasaan Anak Indonesia Hebat</p>
              <p>No: <strong>2</strong> • Nama Siswa: <strong>Siti Nurhaliza</strong> • NIS/NISN: <strong>0145821002</strong> • L/P: <strong>P</strong></p>
            </div>
            <div class="text-right">
              <p>Kelas 5 • Sem 2 (genap)</p>
              <p>TA 2026/2027</p>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-3 mb-3">
            <div>
              <p class="text-[11px] font-bold uppercase text-slate-800 mb-1">A. Penilaian Sikap (8 Dimensi Profil Lulusan)</p>
              <table class="w-full text-xs border-collapse">
                <thead>
                  <tr class="bg-emerald-50">
                    <th class="w-8 text-center">No</th>
                    <th>Dimensi Profil Lulusan</th>
                    <th class="w-16 text-center">Predikat</th>
                  </tr>
                </thead>
                <tbody>
                  
                    <tr>
                      <td class="text-center">1</td>
                      <td>Keimanan &amp; Ketakwaan</td>
                      <td class="text-center font-bold">SB</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">2</td>
                      <td>Kewargaan</td>
                      <td class="text-center font-bold">SB</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">3</td>
                      <td>Penalaran Kritis</td>
                      <td class="text-center font-bold">BSH</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">4</td>
                      <td>Kreativitas</td>
                      <td class="text-center font-bold">SB</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">5</td>
                      <td>Kolaborasi</td>
                      <td class="text-center font-bold">SB</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">6</td>
                      <td>Kemandirian</td>
                      <td class="text-center font-bold">BSH</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">7</td>
                      <td>Kesehatan</td>
                      <td class="text-center font-bold">BSH</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">8</td>
                      <td>Komunikasi</td>
                      <td class="text-center font-bold">SB</td>
                    </tr>
                  
                </tbody>
              </table>
            </div>

            <div>
              <p class="text-[11px] font-bold uppercase text-slate-800 mb-1">B. 7 Kebiasaan Anak Indonesia Hebat</p>
              <table class="w-full text-xs border-collapse">
                <thead>
                  <tr class="bg-emerald-50">
                    <th class="w-8 text-center">No</th>
                    <th>Kebiasaan</th>
                    <th class="w-28 text-center">Capaian</th>
                  </tr>
                </thead>
                <tbody>
                  
                    <tr>
                      <td class="text-center">1</td>
                      <td>Bangun Pagi</td>
                      <td class="text-center font-semibold">Sangat Baik</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">2</td>
                      <td>Beribadah</td>
                      <td class="text-center font-semibold">Sangat Baik</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">3</td>
                      <td>Berolahraga</td>
                      <td class="text-center font-semibold">Cukup</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">4</td>
                      <td>Makan Sehat &amp; Bergizi</td>
                      <td class="text-center font-semibold">Cukup</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">5</td>
                      <td>Gemar Belajar</td>
                      <td class="text-center font-semibold">Cukup</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">6</td>
                      <td>Bermasyarakat</td>
                      <td class="text-center font-semibold">Perlu Bimbingan</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">7</td>
                      <td>Tidur Cepat</td>
                      <td class="text-center font-semibold">Cukup</td>
                    </tr>
                  
                  <tr>
                    <td colspan="2" class="font-bold text-right">Predikat Keseluruhan</td>
                    <td class="text-center font-bold text-edu-800">Cukup</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>

          <div class="p-2.5 bg-slate-50 border border-slate-300 rounded text-xs mb-2.5">
            <p class="font-bold">Deskripsi Sikap Otomatis:</p>
            <p class="mt-0.5">Siti Nurhaliza sangat berkembang pada dimensi Keimanan &amp; Ketakwaan, Kewargaan, Kreativitas, Kolaborasi, Komunikasi; berkembang sesuai harapan pada Penalaran Kritis, Kemandirian, Kesehatan.</p>
          </div>

          
            <div class="text-xs mb-3">
              <p class="font-bold mb-0.5">Catatan Kejadian / Perilaku Terkait:</p>
              <ul class="list-disc pl-5 space-y-0.5">
                <li>[2026-12-21] mengembalikan barang yang di pinjam teman</li>
              </ul>
            </div>
          

          <div class="grid grid-cols-2 gap-6 text-center text-[11px] pt-2">
            <div>
              <p>Mengetahui, Kepala Sekolah</p>
              <div class="h-10"></div>
              <p class="font-bold underline">Ilmiati, S.Pd.</p>
            </div>
            <div>
              <p>Guru Kelas 5</p>
              <div class="h-10"></div>
              <p class="font-bold underline">Isrum Sornanto, S.Pd.</p>
            </div>
          </div>
        </div>
      
        <div class="student-print-sheet border border-slate-700 rounded-xl p-4 bg-white">
          <div class="flex justify-between items-start border-b border-slate-400 pb-2 mb-3 text-xs">
            <div>
              <p class="font-bold uppercase text-edu-900">Lembar Penilaian Sikap &amp; 7 Kebiasaan Anak Indonesia Hebat</p>
              <p>No: <strong>3</strong> • Nama Siswa: <strong>La Ode Rizky Pratama</strong> • NIS/NISN: <strong>0145821003</strong> • L/P: <strong>L</strong></p>
            </div>
            <div class="text-right">
              <p>Kelas 5 • Sem 2 (genap)</p>
              <p>TA 2026/2027</p>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-3 mb-3">
            <div>
              <p class="text-[11px] font-bold uppercase text-slate-800 mb-1">A. Penilaian Sikap (8 Dimensi Profil Lulusan)</p>
              <table class="w-full text-xs border-collapse">
                <thead>
                  <tr class="bg-emerald-50">
                    <th class="w-8 text-center">No</th>
                    <th>Dimensi Profil Lulusan</th>
                    <th class="w-16 text-center">Predikat</th>
                  </tr>
                </thead>
                <tbody>
                  
                    <tr>
                      <td class="text-center">1</td>
                      <td>Keimanan &amp; Ketakwaan</td>
                      <td class="text-center font-bold">BSH</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">2</td>
                      <td>Kewargaan</td>
                      <td class="text-center font-bold">BSH</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">3</td>
                      <td>Penalaran Kritis</td>
                      <td class="text-center font-bold">MB</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">4</td>
                      <td>Kreativitas</td>
                      <td class="text-center font-bold">BSH</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">5</td>
                      <td>Kolaborasi</td>
                      <td class="text-center font-bold">BSH</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">6</td>
                      <td>Kemandirian</td>
                      <td class="text-center font-bold">MB</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">7</td>
                      <td>Kesehatan</td>
                      <td class="text-center font-bold">MB</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">8</td>
                      <td>Komunikasi</td>
                      <td class="text-center font-bold">BSH</td>
                    </tr>
                  
                </tbody>
              </table>
            </div>

            <div>
              <p class="text-[11px] font-bold uppercase text-slate-800 mb-1">B. 7 Kebiasaan Anak Indonesia Hebat</p>
              <table class="w-full text-xs border-collapse">
                <thead>
                  <tr class="bg-emerald-50">
                    <th class="w-8 text-center">No</th>
                    <th>Kebiasaan</th>
                    <th class="w-28 text-center">Capaian</th>
                  </tr>
                </thead>
                <tbody>
                  
                    <tr>
                      <td class="text-center">1</td>
                      <td>Bangun Pagi</td>
                      <td class="text-center font-semibold">Baik</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">2</td>
                      <td>Beribadah</td>
                      <td class="text-center font-semibold">Baik</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">3</td>
                      <td>Berolahraga</td>
                      <td class="text-center font-semibold">Sangat Baik</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">4</td>
                      <td>Makan Sehat &amp; Bergizi</td>
                      <td class="text-center font-semibold">Baik</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">5</td>
                      <td>Gemar Belajar</td>
                      <td class="text-center font-semibold">Cukup</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">6</td>
                      <td>Bermasyarakat</td>
                      <td class="text-center font-semibold">Baik</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">7</td>
                      <td>Tidur Cepat</td>
                      <td class="text-center font-semibold">Baik</td>
                    </tr>
                  
                  <tr>
                    <td colspan="2" class="font-bold text-right">Predikat Keseluruhan</td>
                    <td class="text-center font-bold text-edu-800">Baik</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>

          <div class="p-2.5 bg-slate-50 border border-slate-300 rounded text-xs mb-2.5">
            <p class="font-bold">Deskripsi Sikap Otomatis:</p>
            <p class="mt-0.5">La Ode Rizky Pratama berkembang sesuai harapan pada Keimanan &amp; Ketakwaan, Kewargaan, Kreativitas, Kolaborasi, Komunikasi; mulai berkembang pada Penalaran Kritis, Kemandirian, Kesehatan.</p>
          </div>

          

          <div class="grid grid-cols-2 gap-6 text-center text-[11px] pt-2">
            <div>
              <p>Mengetahui, Kepala Sekolah</p>
              <div class="h-10"></div>
              <p class="font-bold underline">Ilmiati, S.Pd.</p>
            </div>
            <div>
              <p>Guru Kelas 5</p>
              <div class="h-10"></div>
              <p class="font-bold underline">Isrum Sornanto, S.Pd.</p>
            </div>
          </div>
        </div>
      
        <div class="student-print-sheet border border-slate-700 rounded-xl p-4 bg-white">
          <div class="flex justify-between items-start border-b border-slate-400 pb-2 mb-3 text-xs">
            <div>
              <p class="font-bold uppercase text-edu-900">Lembar Penilaian Sikap &amp; 7 Kebiasaan Anak Indonesia Hebat</p>
              <p>No: <strong>4</strong> • Nama Siswa: <strong>Wa Ode Aisyah</strong> • NIS/NISN: <strong>0145821004</strong> • L/P: <strong>P</strong></p>
            </div>
            <div class="text-right">
              <p>Kelas 5 • Sem 2 (genap)</p>
              <p>TA 2026/2027</p>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-3 mb-3">
            <div>
              <p class="text-[11px] font-bold uppercase text-slate-800 mb-1">A. Penilaian Sikap (8 Dimensi Profil Lulusan)</p>
              <table class="w-full text-xs border-collapse">
                <thead>
                  <tr class="bg-emerald-50">
                    <th class="w-8 text-center">No</th>
                    <th>Dimensi Profil Lulusan</th>
                    <th class="w-16 text-center">Predikat</th>
                  </tr>
                </thead>
                <tbody>
                  
                    <tr>
                      <td class="text-center">1</td>
                      <td>Keimanan &amp; Ketakwaan</td>
                      <td class="text-center font-bold">PB</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">2</td>
                      <td>Kewargaan</td>
                      <td class="text-center font-bold">SB</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">3</td>
                      <td>Penalaran Kritis</td>
                      <td class="text-center font-bold">SB</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">4</td>
                      <td>Kreativitas</td>
                      <td class="text-center font-bold">SB</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">5</td>
                      <td>Kolaborasi</td>
                      <td class="text-center font-bold">SB</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">6</td>
                      <td>Kemandirian</td>
                      <td class="text-center font-bold">SB</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">7</td>
                      <td>Kesehatan</td>
                      <td class="text-center font-bold">PB</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">8</td>
                      <td>Komunikasi</td>
                      <td class="text-center font-bold">SB</td>
                    </tr>
                  
                </tbody>
              </table>
            </div>

            <div>
              <p class="text-[11px] font-bold uppercase text-slate-800 mb-1">B. 7 Kebiasaan Anak Indonesia Hebat</p>
              <table class="w-full text-xs border-collapse">
                <thead>
                  <tr class="bg-emerald-50">
                    <th class="w-8 text-center">No</th>
                    <th>Kebiasaan</th>
                    <th class="w-28 text-center">Capaian</th>
                  </tr>
                </thead>
                <tbody>
                  
                    <tr>
                      <td class="text-center">1</td>
                      <td>Bangun Pagi</td>
                      <td class="text-center font-semibold">Sangat Baik</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">2</td>
                      <td>Beribadah</td>
                      <td class="text-center font-semibold">Sangat Baik</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">3</td>
                      <td>Berolahraga</td>
                      <td class="text-center font-semibold">Sangat Baik</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">4</td>
                      <td>Makan Sehat &amp; Bergizi</td>
                      <td class="text-center font-semibold">Sangat Baik</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">5</td>
                      <td>Gemar Belajar</td>
                      <td class="text-center font-semibold">Sangat Baik</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">6</td>
                      <td>Bermasyarakat</td>
                      <td class="text-center font-semibold">Sangat Baik</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">7</td>
                      <td>Tidur Cepat</td>
                      <td class="text-center font-semibold">Sangat Baik</td>
                    </tr>
                  
                  <tr>
                    <td colspan="2" class="font-bold text-right">Predikat Keseluruhan</td>
                    <td class="text-center font-bold text-edu-800">Sangat Baik</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>

          <div class="p-2.5 bg-slate-50 border border-slate-300 rounded text-xs mb-2.5">
            <p class="font-bold">Deskripsi Sikap Otomatis:</p>
            <p class="mt-0.5">Wa Ode Aisyah sangat berkembang pada dimensi Kewargaan, Penalaran Kritis, Kreativitas, Kolaborasi, Kemandirian, Komunikasi; perlu bimbingan pada Keimanan &amp; Ketakwaan, Kesehatan.</p>
          </div>

          

          <div class="grid grid-cols-2 gap-6 text-center text-[11px] pt-2">
            <div>
              <p>Mengetahui, Kepala Sekolah</p>
              <div class="h-10"></div>
              <p class="font-bold underline">Ilmiati, S.Pd.</p>
            </div>
            <div>
              <p>Guru Kelas 5</p>
              <div class="h-10"></div>
              <p class="font-bold underline">Isrum Sornanto, S.Pd.</p>
            </div>
          </div>
        </div>
      
        <div class="student-print-sheet border border-slate-700 rounded-xl p-4 bg-white">
          <div class="flex justify-between items-start border-b border-slate-400 pb-2 mb-3 text-xs">
            <div>
              <p class="font-bold uppercase text-edu-900">Lembar Penilaian Sikap &amp; 7 Kebiasaan Anak Indonesia Hebat</p>
              <p>No: <strong>5</strong> • Nama Siswa: <strong>Muhammad Alif</strong> • NIS/NISN: <strong>0145821005</strong> • L/P: <strong>L</strong></p>
            </div>
            <div class="text-right">
              <p>Kelas 5 • Sem 2 (genap)</p>
              <p>TA 2026/2027</p>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-3 mb-3">
            <div>
              <p class="text-[11px] font-bold uppercase text-slate-800 mb-1">A. Penilaian Sikap (8 Dimensi Profil Lulusan)</p>
              <table class="w-full text-xs border-collapse">
                <thead>
                  <tr class="bg-emerald-50">
                    <th class="w-8 text-center">No</th>
                    <th>Dimensi Profil Lulusan</th>
                    <th class="w-16 text-center">Predikat</th>
                  </tr>
                </thead>
                <tbody>
                  
                    <tr>
                      <td class="text-center">1</td>
                      <td>Keimanan &amp; Ketakwaan</td>
                      <td class="text-center font-bold">BSH</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">2</td>
                      <td>Kewargaan</td>
                      <td class="text-center font-bold">SB</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">3</td>
                      <td>Penalaran Kritis</td>
                      <td class="text-center font-bold">BSH</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">4</td>
                      <td>Kreativitas</td>
                      <td class="text-center font-bold">BSH</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">5</td>
                      <td>Kolaborasi</td>
                      <td class="text-center font-bold">SB</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">6</td>
                      <td>Kemandirian</td>
                      <td class="text-center font-bold">BSH</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">7</td>
                      <td>Kesehatan</td>
                      <td class="text-center font-bold">BSH</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">8</td>
                      <td>Komunikasi</td>
                      <td class="text-center font-bold">SB</td>
                    </tr>
                  
                </tbody>
              </table>
            </div>

            <div>
              <p class="text-[11px] font-bold uppercase text-slate-800 mb-1">B. 7 Kebiasaan Anak Indonesia Hebat</p>
              <table class="w-full text-xs border-collapse">
                <thead>
                  <tr class="bg-emerald-50">
                    <th class="w-8 text-center">No</th>
                    <th>Kebiasaan</th>
                    <th class="w-28 text-center">Capaian</th>
                  </tr>
                </thead>
                <tbody>
                  
                    <tr>
                      <td class="text-center">1</td>
                      <td>Bangun Pagi</td>
                      <td class="text-center font-semibold">Baik</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">2</td>
                      <td>Beribadah</td>
                      <td class="text-center font-semibold">Sangat Baik</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">3</td>
                      <td>Berolahraga</td>
                      <td class="text-center font-semibold">Baik</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">4</td>
                      <td>Makan Sehat &amp; Bergizi</td>
                      <td class="text-center font-semibold">Baik</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">5</td>
                      <td>Gemar Belajar</td>
                      <td class="text-center font-semibold">Baik</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">6</td>
                      <td>Bermasyarakat</td>
                      <td class="text-center font-semibold">Baik</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">7</td>
                      <td>Tidur Cepat</td>
                      <td class="text-center font-semibold">Baik</td>
                    </tr>
                  
                  <tr>
                    <td colspan="2" class="font-bold text-right">Predikat Keseluruhan</td>
                    <td class="text-center font-bold text-edu-800">Baik</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>

          <div class="p-2.5 bg-slate-50 border border-slate-300 rounded text-xs mb-2.5">
            <p class="font-bold">Deskripsi Sikap Otomatis:</p>
            <p class="mt-0.5">Muhammad Alif sangat berkembang pada dimensi Kewargaan, Kolaborasi, Komunikasi; berkembang sesuai harapan pada Keimanan &amp; Ketakwaan, Penalaran Kritis, Kreativitas, Kemandirian, Kesehatan.</p>
          </div>

          

          <div class="grid grid-cols-2 gap-6 text-center text-[11px] pt-2">
            <div>
              <p>Mengetahui, Kepala Sekolah</p>
              <div class="h-10"></div>
              <p class="font-bold underline">Ilmiati, S.Pd.</p>
            </div>
            <div>
              <p>Guru Kelas 5</p>
              <div class="h-10"></div>
              <p class="font-bold underline">Isrum Sornanto, S.Pd.</p>
            </div>
          </div>
        </div>
      
        <div class="student-print-sheet border border-slate-700 rounded-xl p-4 bg-white">
          <div class="flex justify-between items-start border-b border-slate-400 pb-2 mb-3 text-xs">
            <div>
              <p class="font-bold uppercase text-edu-900">Lembar Penilaian Sikap &amp; 7 Kebiasaan Anak Indonesia Hebat</p>
              <p>No: <strong>6</strong> • Nama Siswa: <strong>WA ODE RAMHAWATI</strong> • NIS/NISN: <strong>023455</strong> • L/P: <strong>L</strong></p>
            </div>
            <div class="text-right">
              <p>Kelas 5 • Sem 2 (genap)</p>
              <p>TA 2026/2027</p>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-3 mb-3">
            <div>
              <p class="text-[11px] font-bold uppercase text-slate-800 mb-1">A. Penilaian Sikap (8 Dimensi Profil Lulusan)</p>
              <table class="w-full text-xs border-collapse">
                <thead>
                  <tr class="bg-emerald-50">
                    <th class="w-8 text-center">No</th>
                    <th>Dimensi Profil Lulusan</th>
                    <th class="w-16 text-center">Predikat</th>
                  </tr>
                </thead>
                <tbody>
                  
                    <tr>
                      <td class="text-center">1</td>
                      <td>Keimanan &amp; Ketakwaan</td>
                      <td class="text-center font-bold">BSH</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">2</td>
                      <td>Kewargaan</td>
                      <td class="text-center font-bold">BSH</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">3</td>
                      <td>Penalaran Kritis</td>
                      <td class="text-center font-bold">BSH</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">4</td>
                      <td>Kreativitas</td>
                      <td class="text-center font-bold">BSH</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">5</td>
                      <td>Kolaborasi</td>
                      <td class="text-center font-bold">BSH</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">6</td>
                      <td>Kemandirian</td>
                      <td class="text-center font-bold">BSH</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">7</td>
                      <td>Kesehatan</td>
                      <td class="text-center font-bold">BSH</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">8</td>
                      <td>Komunikasi</td>
                      <td class="text-center font-bold">BSH</td>
                    </tr>
                  
                </tbody>
              </table>
            </div>

            <div>
              <p class="text-[11px] font-bold uppercase text-slate-800 mb-1">B. 7 Kebiasaan Anak Indonesia Hebat</p>
              <table class="w-full text-xs border-collapse">
                <thead>
                  <tr class="bg-emerald-50">
                    <th class="w-8 text-center">No</th>
                    <th>Kebiasaan</th>
                    <th class="w-28 text-center">Capaian</th>
                  </tr>
                </thead>
                <tbody>
                  
                    <tr>
                      <td class="text-center">1</td>
                      <td>Bangun Pagi</td>
                      <td class="text-center font-semibold">Baik</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">2</td>
                      <td>Beribadah</td>
                      <td class="text-center font-semibold">Baik</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">3</td>
                      <td>Berolahraga</td>
                      <td class="text-center font-semibold">Baik</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">4</td>
                      <td>Makan Sehat &amp; Bergizi</td>
                      <td class="text-center font-semibold">Baik</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">5</td>
                      <td>Gemar Belajar</td>
                      <td class="text-center font-semibold">Baik</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">6</td>
                      <td>Bermasyarakat</td>
                      <td class="text-center font-semibold">Baik</td>
                    </tr>
                  
                    <tr>
                      <td class="text-center">7</td>
                      <td>Tidur Cepat</td>
                      <td class="text-center font-semibold">Baik</td>
                    </tr>
                  
                  <tr>
                    <td colspan="2" class="font-bold text-right">Predikat Keseluruhan</td>
                    <td class="text-center font-bold text-edu-800">Baik</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>

          <div class="p-2.5 bg-slate-50 border border-slate-300 rounded text-xs mb-2.5">
            <p class="font-bold">Deskripsi Sikap Otomatis:</p>
            <p class="mt-0.5">WA ODE RAMHAWATI berkembang sesuai harapan pada Keimanan &amp; Ketakwaan, Kewargaan, Penalaran Kritis, Kreativitas, Kolaborasi, Kemandirian, Kesehatan, Komunikasi.</p>
          </div>

          

          <div class="grid grid-cols-2 gap-6 text-center text-[11px] pt-2">
            <div>
              <p>Mengetahui, Kepala Sekolah</p>
              <div class="h-10"></div>
              <p class="font-bold underline">Ilmiati, S.Pd.</p>
            </div>
            <div>
              <p>Guru Kelas 5</p>
              <div class="h-10"></div>
              <p class="font-bold underline">Isrum Sornanto, S.Pd.</p>
            </div>
          </div>
        </div>
      </div>
      </section>

      <!-- 4E. KOKURIKULER & PENILAIAN -->
      <section id="view-kokurikuler" class="view-section space-y-5 animate-fade-in hidden">
        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-4 no-print">
          <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-4">
            <form onsubmit="addCocurricular(event)" class="flex flex-wrap items-end gap-2.5 flex-1">
              <div class="flex-1 min-w-[220px]">
                <label class="block text-xs font-semibold text-slate-700 mb-1">Tambah Kegiatan / Projek Kokurikuler</label>
                <input id="kokuNameInput" type="text" required="" placeholder="Contoh: Projek Kokurikuler Lingkungan Sekolah" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-edu-600">
              </div>
              <button type="submit" class="px-4 py-2 rounded-xl bg-edu-700 hover:bg-edu-800 text-white text-sm font-semibold transition">
                + Tambah Projek
              </button>
            </form>

            <div class="flex flex-wrap items-center gap-2.5">
              <label for="selectKoku" class="text-xs font-bold uppercase tracking-wide text-slate-500">Projek Aktif:</label>
              <select id="selectKoku" onchange="onChangeKoku()" class="px-3.5 py-2 rounded-xl border border-slate-300 text-sm font-semibold bg-white text-slate-800 focus:outline-none focus:ring-2 focus:ring-edu-600 min-w-[200px]"><option value="koku_1797679708286" selected="">pembuatan taman sekolah</option></select>
              <label for="selectKokuFase" class="text-xs font-bold uppercase tracking-wide text-slate-500">Fase:</label>
              <select id="selectKokuFase" onchange="onChangeKokuFase()" class="px-3.5 py-2 rounded-xl border border-slate-300 text-sm font-bold bg-edu-50 text-edu-900 focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="A">Fase A (Kelas 1–2 SD)</option>
                <option value="B">Fase B (Kelas 3–4 SD)</option>
                <option value="C" selected="">Fase C (Kelas 5–6 SD)</option>
              </select>
              <button type="button" onclick="fillAllKokuAutoReflection()" class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold transition">
                Isi Refleksi Otomatis Semua
              </button>
              <button type="button" onclick="exportCocurricularCSV()" class="px-3.5 py-2 rounded-xl bg-sky-600 hover:bg-sky-500 text-white text-xs font-semibold transition">
                Export CSV
              </button>
              <button type="button" onclick="deleteActiveKoku()" class="px-3.5 py-2 rounded-xl bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-200 text-xs font-semibold transition">
                Hapus Projek
              </button>
            </div>
          </div>

          <div id="kokuFaseGuide" class="pt-3 border-t border-slate-200 grid grid-cols-1 lg:grid-cols-2 gap-4 text-xs">
        <div class="p-3.5 rounded-xl bg-edu-50/70 border border-edu-200 space-y-2">
          <div class="flex items-center justify-between">
            <h4 class="font-bold text-edu-900">A. 8 Dimensi Profil Lulusan &amp; Orientasi FASE A (Kelas 1–2 SD)</h4>
            <span class="px-2 py-0.5 rounded bg-edu-700 text-white text-[10px] font-bold">Wajib Terintegrasi</span>
          </div>
          <ul class="list-disc pl-4 space-y-0.5 text-slate-700">
            <li>Mengenal dan mengikuti aturan sederhana.</li><li>Meniru contoh perilaku positif.</li><li>Berpartisipasi dalam kegiatan sederhana.</li><li>Berbagi dan bekerja sama dengan teman.</li><li>Menyelesaikan tugas dengan bantuan guru.</li><li>Mengungkapkan pengalaman melalui gambar, cerita, atau demonstrasi.</li>
          </ul>
          <div class="pt-1.5 border-t border-edu-200/80 grid grid-cols-1 sm:grid-cols-2 gap-1.5 text-[11px] text-slate-600">
            <div><strong class="text-edu-900">Keimanan &amp; Ketakwaan:</strong> Mensyukuri ciptaan Tuhan, bersikap jujur, berakhlak mulia, dan peduli terhadap sesama serta lingkungan.</div><div><strong class="text-edu-900">Kewargaan:</strong> Menaati aturan, menghargai keberagaman, menunjukkan integritas, dan berperan aktif dalam kepentingan bersama.</div><div><strong class="text-edu-900">Penalaran Kritis:</strong> Mengidentifikasi masalah/isu, mengolah bukti atau informasi, mengevaluasi hasil, dan menarik kesimpulan logis.</div><div><strong class="text-edu-900">Kreativitas:</strong> Mengembangkan gagasan orisinal, merancang karya/aksi nyata, dan menyesuaikan solusi dengan konteks.</div><div><strong class="text-edu-900">Kolaborasi:</strong> Berbagi peran secara adil, bekerja sama dalam kelompok, mengelola perbedaan pendapat, dan menjaga kekompakan.</div><div><strong class="text-edu-900">Kemandirian:</strong> Mengatur waktu &amp; perlengkapan, menyelesaikan tugas sesuai tanggung jawab, serta melakukan refleksi diri.</div><div><strong class="text-edu-900">Kesehatan:</strong> Menjaga kebersihan, keselamatan kerja, dan keseimbangan fisik-mental selama proses projek berlangsung.</div><div><strong class="text-edu-900">Komunikasi:</strong> Menyampaikan gagasan, dokumentasi, dan presentasi hasil projek secara jelas, santun, dan sistematis.</div>
          </div>
        </div>
        <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200 space-y-2">
          <h4 class="font-bold text-slate-800">B. Alur Proses Kerja &amp; Pemetaan Tahapan (FASE A (Kelas 1–2 SD))</h4>
          <ol class="list-decimal pl-4 space-y-0.5 text-slate-700">
            <li>Mengenali kegiatan dan lingkungan.</li><li>Mengamati contoh.</li><li>Mengikuti arahan guru.</li><li>Melaksanakan kegiatan sederhana.</li><li>Menunjukkan hasil.</li><li>Melakukan refleksi sederhana.</li>
          </ol>
          <div class="pt-1.5 border-t border-slate-200 space-y-1 text-[11px]">
            <div class="text-slate-700"><span class="font-bold text-edu-800">Tahap 1–2: Mengenali &amp; Mengamati:</span> Keimanan &amp; Ketakwaan, Penalaran Kritis</div><div class="text-slate-700"><span class="font-bold text-edu-800">Tahap 3–4: Mengikuti Arahan &amp; Melaksanakan:</span> Kolaborasi, Kemandirian, Kreativitas, Kesehatan</div><div class="text-slate-700"><span class="font-bold text-edu-800">Tahap 5–6: Menunjukkan Hasil &amp; Refleksi:</span> Komunikasi, Kewargaan</div>
          </div>
        </div>
      </div>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden print-card">
          <div class="overflow-x-auto table-scroll">
            <table class="w-full text-left border-collapse text-sm">
              <thead id="kokuHead">
        <tr class="bg-edu-900 text-emerald-50 text-[11px] font-bold">
          <th rowspan="2" class="py-3 px-3 text-center border border-edu-800 w-10">No</th>
          <th rowspan="2" class="py-3 px-4 border border-edu-800 min-w-[190px]">Nama Siswa</th>
          <th colspan="2" class="py-2 px-2 text-center border border-edu-700">Tahap 1–2: Mengenali &amp; Mengamati</th><th colspan="4" class="py-2 px-2 text-center border border-edu-700">Tahap 3–4: Mengikuti Arahan &amp; Melaksanakan</th><th colspan="2" class="py-2 px-2 text-center border border-edu-700">Tahap 5–6: Menunjukkan Hasil &amp; Refleksi</th>
          <th rowspan="2" class="py-3 px-3 text-center border border-edu-800 bg-edu-800 min-w-[130px]">Predikat Akhir</th>
          <th rowspan="2" class="py-3 px-3 text-center border border-edu-800 bg-edu-800 min-w-[260px]">Catatan Proses &amp; Refleksi (Otomatis)</th>
        </tr>
      
        <tr class="bg-edu-700 text-white text-xs font-bold">
          <th title="Mensyukuri ciptaan Tuhan, bersikap jujur, berakhlak mulia, dan peduli terhadap sesama serta lingkungan." class="py-2.5 px-2 text-center border border-edu-800 min-w-[135px]">Keimanan &amp; Ketakwaan</th><th title="Mengidentifikasi masalah/isu, mengolah bukti atau informasi, mengevaluasi hasil, dan menarik kesimpulan logis." class="py-2.5 px-2 text-center border border-edu-800 min-w-[135px]">Penalaran Kritis</th><th title="Berbagi peran secara adil, bekerja sama dalam kelompok, mengelola perbedaan pendapat, dan menjaga kekompakan." class="py-2.5 px-2 text-center border border-edu-800 min-w-[135px]">Kolaborasi</th><th title="Mengatur waktu &amp; perlengkapan, menyelesaikan tugas sesuai tanggung jawab, serta melakukan refleksi diri." class="py-2.5 px-2 text-center border border-edu-800 min-w-[135px]">Kemandirian</th><th title="Mengembangkan gagasan orisinal, merancang karya/aksi nyata, dan menyesuaikan solusi dengan konteks." class="py-2.5 px-2 text-center border border-edu-800 min-w-[135px]">Kreativitas</th><th title="Menjaga kebersihan, keselamatan kerja, dan keseimbangan fisik-mental selama proses projek berlangsung." class="py-2.5 px-2 text-center border border-edu-800 min-w-[135px]">Kesehatan</th><th title="Menyampaikan gagasan, dokumentasi, dan presentasi hasil projek secara jelas, santun, dan sistematis." class="py-2.5 px-2 text-center border border-edu-800 min-w-[135px]">Komunikasi</th><th title="Menaati aturan, menghargai keberagaman, menunjukkan integritas, dan berperan aktif dalam kepentingan bersama." class="py-2.5 px-2 text-center border border-edu-800 min-w-[135px]">Kewargaan</th>
        </tr>
      </thead>
              <tbody id="kokuBody" class="divide-y divide-slate-200">
          <tr class="hover:bg-slate-50/70 transition">
            <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">1</td>
            <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">Ahmad Fadil</td>
            
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s1', 'keimanan_ketakwaan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup" selected="">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s1', 'penalaran_kritis', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup" selected="">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s1', 'kolaborasi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup" selected="">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s1', 'kemandirian', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup" selected="">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s1', 'kreativitas', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup" selected="">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s1', 'kesehatan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup" selected="">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s1', 'komunikasi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup" selected="">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s1', 'kewargaan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik">Baik</option><option value="Cukup" selected="">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td id="koku_pred_s1" class="py-2.5 px-3 text-center border border-slate-200">
              <span class="inline-block px-2.5 py-0.5 rounded-full text-[11px] font-semibold border text-amber-800 bg-amber-100 border-amber-200">Cukup</span>
            </td>
            <td class="py-1.5 px-2 border border-slate-200">
              <input id="koku_note_s1" type="text" value="Pada projek &quot;pembuatan taman sekolah&quot; (Fase A), Ahmad Fadil perlu penguatan pada Keimanan &amp; Ketakwaan, Kewargaan, Penalaran Kritis, Kreativitas, Kolaborasi, Kemandirian, Kesehatan, Komunikasi." oninput="setKokuNote('s1', this.value)" placeholder="Catatan fase &amp; refleksi..." class="print-clean-input w-full px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs focus:outline-none focus:ring-2 focus:ring-edu-600">
            </td>
          </tr>
        
          <tr class="hover:bg-slate-50/70 transition">
            <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">2</td>
            <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">Siti Nurhaliza</td>
            
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s2', 'keimanan_ketakwaan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s2', 'penalaran_kritis', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s2', 'kolaborasi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s2', 'kemandirian', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s2', 'kreativitas', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s2', 'kesehatan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s2', 'komunikasi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s2', 'kewargaan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td id="koku_pred_s2" class="py-2.5 px-3 text-center border border-slate-200">
              <span class="inline-block px-2.5 py-0.5 rounded-full text-[11px] font-semibold border text-sky-800 bg-sky-100 border-sky-200">Baik</span>
            </td>
            <td class="py-1.5 px-2 border border-slate-200">
              <input id="koku_note_s2" type="text" value="Pada projek &quot;pembuatan taman sekolah&quot; (Fase A), Siti Nurhaliza terlibat aktif pada Keimanan &amp; Ketakwaan, Kewargaan, Penalaran Kritis, Kreativitas, Kolaborasi, Kemandirian, Kesehatan, Komunikasi." oninput="setKokuNote('s2', this.value)" placeholder="Catatan fase &amp; refleksi..." class="print-clean-input w-full px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs focus:outline-none focus:ring-2 focus:ring-edu-600">
            </td>
          </tr>
        
          <tr class="hover:bg-slate-50/70 transition">
            <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">3</td>
            <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">La Ode Rizky Pratama</td>
            
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s3', 'keimanan_ketakwaan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s3', 'penalaran_kritis', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s3', 'kolaborasi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s3', 'kemandirian', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s3', 'kreativitas', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s3', 'kesehatan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s3', 'komunikasi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s3', 'kewargaan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td id="koku_pred_s3" class="py-2.5 px-3 text-center border border-slate-200">
              <span class="inline-block px-2.5 py-0.5 rounded-full text-[11px] font-semibold border text-sky-800 bg-sky-100 border-sky-200">Baik</span>
            </td>
            <td class="py-1.5 px-2 border border-slate-200">
              <input id="koku_note_s3" type="text" value="Pada projek &quot;pembuatan taman sekolah&quot; (Fase A), La Ode Rizky Pratama terlibat aktif pada Keimanan &amp; Ketakwaan, Kewargaan, Penalaran Kritis, Kreativitas, Kolaborasi, Kemandirian, Kesehatan, Komunikasi." oninput="setKokuNote('s3', this.value)" placeholder="Catatan fase &amp; refleksi..." class="print-clean-input w-full px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs focus:outline-none focus:ring-2 focus:ring-edu-600">
            </td>
          </tr>
        
          <tr class="hover:bg-slate-50/70 transition">
            <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">4</td>
            <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">Wa Ode Aisyah</td>
            
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s4', 'keimanan_ketakwaan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s4', 'penalaran_kritis', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s4', 'kolaborasi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s4', 'kemandirian', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s4', 'kreativitas', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s4', 'kesehatan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s4', 'komunikasi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s4', 'kewargaan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td id="koku_pred_s4" class="py-2.5 px-3 text-center border border-slate-200">
              <span class="inline-block px-2.5 py-0.5 rounded-full text-[11px] font-semibold border text-sky-800 bg-sky-100 border-sky-200">Baik</span>
            </td>
            <td class="py-1.5 px-2 border border-slate-200">
              <input id="koku_note_s4" type="text" value="Pada projek &quot;pembuatan taman sekolah&quot; (Fase A), Wa Ode Aisyah terlibat aktif pada Keimanan &amp; Ketakwaan, Kewargaan, Penalaran Kritis, Kreativitas, Kolaborasi, Kemandirian, Kesehatan, Komunikasi." oninput="setKokuNote('s4', this.value)" placeholder="Catatan fase &amp; refleksi..." class="print-clean-input w-full px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs focus:outline-none focus:ring-2 focus:ring-edu-600">
            </td>
          </tr>
        
          <tr class="hover:bg-slate-50/70 transition">
            <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">5</td>
            <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">Muhammad Alif</td>
            
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s5', 'keimanan_ketakwaan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s5', 'penalaran_kritis', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s5', 'kolaborasi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s5', 'kemandirian', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s5', 'kreativitas', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s5', 'kesehatan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s5', 'komunikasi', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('s5', 'kewargaan', this.value)" class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="Sangat Baik">Sangat Baik</option><option value="Baik" selected="">Baik</option><option value="Cukup">Cukup</option><option value="Perlu Bimbingan">Perlu Bimbingan</option>
              </select>
            </td>
          
            <td id="koku_pred_s5" class="py-2.5 px-3 text-center border border-slate-200">
              <span class="inline-block px-2.5 py-0.5 rounded-full text-[11px] font-semibold border text-sky-800 bg-sky-100 border-sky-200">Baik</span>
            </td>
            <td class="py-1.5 px-2 border border-slate-200">
              <input id="koku_note_s5" type="text" value="Pada projek &quot;pembuatan taman sekolah&quot; (Fase A), Muhammad Alif terlibat aktif pada Keimanan &amp; Ketakwaan, Kewargaan, Penalaran Kritis, Kreativitas, Kolaborasi, Kemandirian, Kesehatan, Komunikasi." oninput="setKokuNote('s5', this.value)" placeholder="Catatan fase &amp; refleksi..." class="print-clean-input w-full px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs focus:outline-none focus:ring-2 focus:ring-edu-600">
            </td>
          </tr>
        </tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- 5. REKAP NILAI AKHIR (LEGER) -->
      <section id="view-leger" class="view-section space-y-4 animate-fade-in hidden">
        <div class="bg-white rounded-2xl p-4 border border-slate-200 shadow-sm flex flex-wrap items-center justify-between gap-3 no-print">
          <div>
            <h3 class="text-sm font-bold text-slate-800">Rekap Nilai Akhir (Leger Kelas)</h3>
            <p class="text-xs text-slate-500">Gabungan rata-rata seluruh mata pelajaran &amp; peringkat otomatis.</p>
          </div>
          <button onclick="exportLegerCSV()" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-sky-600 hover:bg-sky-500 text-white text-sm font-semibold transition">
            Export Leger CSV
          </button>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden print-card">
          <div class="overflow-x-auto table-scroll">
            <table class="w-full text-left border-collapse text-sm">
              <thead id="legerHead"></thead>
              <tbody id="legerBody" class="divide-y divide-slate-200"></tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- 5B. LAPORAN PENDIDIKAN TERINTEGRASI -->
      <section id="view-laporan" class="view-section space-y-5 animate-fade-in hidden">
        <div class="bg-white rounded-2xl p-4 sm:p-5 border border-slate-200 shadow-sm flex flex-col lg:flex-row lg:items-center justify-between gap-3 no-print">
          <div>
            <h3 class="text-sm font-bold text-slate-800">Laporan Pendidikan Terintegrasi</h3>
            <p class="text-xs text-slate-500">Menyatukan Data Siswa, Absensi Harian, Nilai Mapel &amp; Peringkat, Ekskul, 7 Kebiasaan Hebat, Sikap (8 Profil Lulusan), dan Kokurikuler.</p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <label for="selectLaporanStudent" class="text-xs font-bold text-slate-600">Pilih Siswa:</label>
            <select id="selectLaporanStudent" onchange="renderLaporanPendidikan()" class="px-3.5 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white text-slate-800"><option value="s1">Ahmad Fadil (0145821001)</option><option value="s2">Siti Nurhaliza (0145821002)</option><option value="s3">La Ode Rizky Pratama (0145821003)</option><option value="s4">Wa Ode Aisyah (0145821004)</option><option value="s5">Muhammad Alif (0145821005)</option></select>
            <button onclick="exportLaporanCSV()" class="px-3.5 py-2 rounded-xl bg-sky-600 hover:bg-sky-500 text-white text-xs font-semibold transition">
              Export CSV
            </button>
            <button onclick="printReport()" class="px-3.5 py-2 rounded-xl bg-edu-700 hover:bg-edu-800 text-white text-xs font-semibold transition">
              Cetak Laporan Siswa
            </button>
          </div>
        </div>

        <div id="laporanPendidikanContent" class="space-y-5">
        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm grid grid-cols-2 sm:grid-cols-4 gap-4 text-xs">
          <div><p class="text-slate-500">Nama Siswa</p><p class="text-sm font-bold text-slate-800">Ahmad Fadil</p></div>
          <div><p class="text-slate-500">NIS / NISN</p><p class="text-sm font-mono font-bold text-slate-800">0145821001</p></div>
          <div><p class="text-slate-500">Rata-rata Akhir</p><p class="text-sm font-extrabold text-edu-800">84.7</p></div>
          <div><p class="text-slate-500">Peringkat Kelas</p><p class="text-sm font-extrabold text-slate-800">#2</p></div>
        </div>

        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-2">
          <h4 class="text-sm font-bold text-slate-800">1. Nilai Akademik Mata Pelajaran</h4>
          <div class="overflow-x-auto"><table class="w-full text-xs border-collapse border border-slate-200">
            <thead><tr class="bg-edu-50 text-edu-900"><th class="py-2 px-3 text-left">Kode</th><th class="py-2 px-3 text-left">Mata Pelajaran</th><th class="py-2 px-3 text-center">Rata TP</th><th class="py-2 px-3 text-center">UTS</th><th class="py-2 px-3 text-center">UAS</th><th class="py-2 px-3 text-center">Nilai Akhir</th></tr></thead>
            <tbody class="divide-y divide-slate-200">
          <tr>
            <td class="py-2 px-3 font-semibold">IPAS</td>
            <td class="py-2 px-3">Ilmu Pengetahuan Alam dan Sosial</td>
            <td class="py-2 px-3 text-center">82.8</td>
            <td class="py-2 px-3 text-center">-</td>
            <td class="py-2 px-3 text-center">72</td>
            <td class="py-2 px-3 text-center font-bold text-edu-800">80.1</td>
          </tr>
        
          <tr>
            <td class="py-2 px-3 font-semibold">MTK</td>
            <td class="py-2 px-3">Matematika</td>
            <td class="py-2 px-3 text-center">84.0</td>
            <td class="py-2 px-3 text-center">-</td>
            <td class="py-2 px-3 text-center">-</td>
            <td class="py-2 px-3 text-center font-bold text-edu-800">84.0</td>
          </tr>
        
          <tr>
            <td class="py-2 px-3 font-semibold">BINDO</td>
            <td class="py-2 px-3">Bahasa Indonesia</td>
            <td class="py-2 px-3 text-center">90.0</td>
            <td class="py-2 px-3 text-center">-</td>
            <td class="py-2 px-3 text-center">-</td>
            <td class="py-2 px-3 text-center font-bold text-edu-800">90.0</td>
          </tr>
        
          <tr>
            <td class="py-2 px-3 font-semibold">PPKN</td>
            <td class="py-2 px-3">Pendidikan Pancasila</td>
            <td class="py-2 px-3 text-center">-</td>
            <td class="py-2 px-3 text-center">-</td>
            <td class="py-2 px-3 text-center">-</td>
            <td class="py-2 px-3 text-center font-bold text-edu-800">-</td>
          </tr>
        
          <tr>
            <td class="py-2 px-3 font-semibold">SENI</td>
            <td class="py-2 px-3">Seni Rupa</td>
            <td class="py-2 px-3 text-center">-</td>
            <td class="py-2 px-3 text-center">-</td>
            <td class="py-2 px-3 text-center">-</td>
            <td class="py-2 px-3 text-center font-bold text-edu-800">-</td>
          </tr>
        
          <tr>
            <td class="py-2 px-3 font-semibold">KODING</td>
            <td class="py-2 px-3">Koding</td>
            <td class="py-2 px-3 text-center">-</td>
            <td class="py-2 px-3 text-center">-</td>
            <td class="py-2 px-3 text-center">-</td>
            <td class="py-2 px-3 text-center font-bold text-edu-800">-</td>
          </tr>
        </tbody>
          </table></div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">
          <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-2">
            <h4 class="text-sm font-bold text-slate-800">2. Rekap Absensi Harian</h4>
            <p class="text-xs text-slate-600">Hadir: <strong>2</strong> • Izin: <strong>0</strong> • Sakit: <strong>0</strong> • Alpha: <strong>0</strong> • Persentase: <strong>100%</strong></p>
          </div>
          <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-2">
            <h4 class="text-sm font-bold text-slate-800">3. 7 Kebiasaan Anak Indonesia Hebat</h4>
            <p class="text-xs text-slate-700">Predikat: <strong class="text-edu-800">Cukup</strong></p>
            <p class="text-[11px] text-slate-600">Bangun Pagi: Cukup • Beribadah: Cukup • Berolahraga: Cukup • Makan Sehat &amp; Bergizi: Cukup • Gemar Belajar: Cukup • Bermasyarakat: Cukup • Tidur Cepat: Cukup</p>
          </div>
        </div>

        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-2">
          <h4 class="text-sm font-bold text-slate-800">4. Penilaian Sikap (8 Dimensi Profil Lulusan)</h4>
          <p class="text-xs text-slate-700">Ahmad Fadil sangat berkembang pada dimensi Keimanan &amp; Ketakwaan, Kewargaan, Penalaran Kritis, Kolaborasi, Komunikasi; berkembang sesuai harapan pada Kreativitas, Kemandirian, Kesehatan.</p>
          <div class="flex flex-wrap gap-2 pt-1">
            <span class="px-2.5 py-1 rounded-lg bg-slate-100 text-xs font-semibold">Keimanan &amp; Ketakwaan: <strong>SB</strong></span><span class="px-2.5 py-1 rounded-lg bg-slate-100 text-xs font-semibold">Kewargaan: <strong>SB</strong></span><span class="px-2.5 py-1 rounded-lg bg-slate-100 text-xs font-semibold">Penalaran Kritis: <strong>SB</strong></span><span class="px-2.5 py-1 rounded-lg bg-slate-100 text-xs font-semibold">Kreativitas: <strong>BSH</strong></span><span class="px-2.5 py-1 rounded-lg bg-slate-100 text-xs font-semibold">Kolaborasi: <strong>SB</strong></span><span class="px-2.5 py-1 rounded-lg bg-slate-100 text-xs font-semibold">Kemandirian: <strong>BSH</strong></span><span class="px-2.5 py-1 rounded-lg bg-slate-100 text-xs font-semibold">Kesehatan: <strong>BSH</strong></span><span class="px-2.5 py-1 rounded-lg bg-slate-100 text-xs font-semibold">Komunikasi: <strong>SB</strong></span>
          </div>
        </div>

        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-2">
          <h4 class="text-sm font-bold text-slate-800">5. Kokurikuler</h4>
          <div class="overflow-x-auto"><table class="w-full text-xs border-collapse border border-slate-200">
            <thead><tr class="bg-edu-50 text-edu-900"><th class="py-2 px-3 text-left">Projek</th><th class="py-2 px-3 text-center">Predikat</th><th class="py-2 px-3 text-left">Catatan Refleksi</th></tr></thead>
            <tbody class="divide-y divide-slate-200"><tr><td class="py-2 px-3 font-semibold">pembuatan taman sekolah (Fase A)</td><td class="py-2 px-3 text-center font-bold">Cukup</td><td class="py-2 px-3 text-xs">Pada projek "pembuatan taman sekolah" (Fase A), Ahmad Fadil perlu penguatan pada Keimanan &amp; Ketakwaan, Kewargaan, Penalaran Kritis, Kreativitas, Kolaborasi, Kemandirian, Kesehatan, Komunikasi.</td></tr></tbody>
          </table></div>
        </div>

        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-2">
          <h4 class="text-sm font-bold text-slate-800">6. Ekstrakurikuler</h4>
          <div class="overflow-x-auto"><table class="w-full text-xs border-collapse border border-slate-200">
            <thead><tr class="bg-edu-50 text-edu-900"><th class="py-2 px-3 text-left">Kegiatan</th><th class="py-2 px-3 text-center">H</th><th class="py-2 px-3 text-center">I</th><th class="py-2 px-3 text-center">S</th><th class="py-2 px-3 text-center">A</th><th class="py-2 px-3 text-center">% Hadir</th></tr></thead>
            <tbody class="divide-y divide-slate-200"><tr><td class="py-2 px-3 font-semibold">Pramuka</td><td class="py-2 px-3 text-center">2</td><td class="py-2 px-3 text-center">0</td><td class="py-2 px-3 text-center">0</td><td class="py-2 px-3 text-center">0</td><td class="py-2 px-3 text-center font-bold">100%</td></tr><tr><td class="py-2 px-3 font-semibold">Futsal</td><td class="py-2 px-3 text-center">1</td><td class="py-2 px-3 text-center">0</td><td class="py-2 px-3 text-center">0</td><td class="py-2 px-3 text-center">0</td><td class="py-2 px-3 text-center font-bold">100%</td></tr></tbody>
          </table></div>
        </div>
      </div>
      </section>

      <!-- 6. CADANGAN DATA -->
      <section id="view-cadangan" class="view-section hidden space-y-5 animate-fade-in">
        <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
          <div class="bg-white rounded-2xl p-6 border border-slate-200 shadow-sm flex flex-col justify-between">
            <div>
              <div class="w-12 h-12 rounded-xl bg-edu-50 text-edu-700 flex items-center justify-center mb-4">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"></path>
                </svg>
              </div>
              <h3 class="text-base font-bold text-slate-800">Backup Seluruh Data (JSON)</h3>
              <p class="text-sm text-slate-500 mt-1">Simpan seluruh data siswa, absensi harian, mata pelajaran, BAB, KKTP, TP, UTS, UAS, kebiasaan, sikap, kokurikuler, dan pengaturan sekolah ke file JSON.</p>
            </div>
            <div class="mt-5 flex flex-wrap gap-2">
              <button onclick="backupJSON()" class="px-4 py-2.5 rounded-xl bg-edu-700 hover:bg-edu-800 text-white text-sm font-semibold transition">
                Download Backup JSON
              </button>
              <button onclick="exportLegerCSV()" class="px-4 py-2.5 rounded-xl bg-sky-600 hover:bg-sky-500 text-white text-sm font-semibold transition">
                Export Leger CSV
              </button>
            </div>
          </div>

          <div class="bg-white rounded-2xl p-6 border border-slate-200 shadow-sm flex flex-col justify-between">
            <div>
              <div class="w-12 h-12 rounded-xl bg-amber-50 text-amber-700 flex items-center justify-center mb-4">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12"></path>
                </svg>
              </div>
              <h3 class="text-base font-bold text-slate-800">Restore Data dari Backup (JSON)</h3>
              <p class="text-sm text-slate-500 mt-1">Pulihkan seluruh data dari file backup JSON sebelumnya (mendukung format backup lama maupun baru).</p>
            </div>
            <div class="mt-5">
              <input id="restoreJsonInput" type="file" accept=".json,application/json" class="hidden" onchange="restoreJSON(event)">
              <button onclick="document.getElementById('restoreJsonInput').click()" class="px-4 py-2.5 rounded-xl bg-amber-600 hover:bg-amber-700 text-white text-sm font-semibold transition">
                Pilih File Backup JSON
              </button>
            </div>
          </div>
        </div>

        <div class="bg-rose-50 rounded-2xl p-5 border border-rose-200 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
          <div>
            <h4 class="text-sm font-bold text-rose-800">Reset ke Data Awal Contoh</h4>
            <p class="text-xs text-rose-700 mt-0.5">Mengembalikan aplikasi ke data contoh awal (Kelas 5 UPTD SD Negeri 8 Watopute).</p>
          </div>
          <button onclick="confirmResetApp()" class="px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-sm font-semibold transition shrink-0">
            Reset Aplikasi
          </button>
        </div>
      </section>

      <!-- 7. PENGATURAN SEKOLAH -->
      <section id="view-pengaturan" class="view-section hidden animate-fade-in">
        <div class="bg-white rounded-2xl p-6 border border-slate-200 shadow-sm max-w-3xl">
          <h3 class="text-base font-bold text-slate-800 mb-4">Pengaturan Identitas Sekolah &amp; Laporan</h3>
          <form onsubmit="saveSettings(event)" class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div class="sm:col-span-2">
              <label class="block text-xs font-semibold text-slate-700 mb-1">Nama Sekolah</label>
              <input id="setSchool" type="text" required="" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-edu-600">
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Kelas</label>
              <input id="setClass" type="text" required="" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-edu-600">
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Semester</label>
              <input id="setSemester" type="text" required="" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-edu-600">
            </div>
            <div class="sm:col-span-2">
              <label class="block text-xs font-semibold text-slate-700 mb-1">Tahun Ajaran</label>
              <input id="setYear" type="text" required="" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-edu-600">
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Nama Guru Kelas</label>
              <input id="setTeacher" type="text" required="" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-edu-600">
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">NIP Guru Kelas</label>
              <input id="setTeacherNip" type="text" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-edu-600">
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Nama Kepala Sekolah</label>
              <input id="setPrincipal" type="text" required="" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-edu-600">
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">NIP Kepala Sekolah</label>
              <input id="setPrincipalNip" type="text" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-edu-600">
            </div>
            <div class="sm:col-span-2 pt-2">
              <button type="submit" class="px-5 py-2.5 rounded-xl bg-edu-700 hover:bg-edu-800 text-white text-sm font-semibold transition">
                Simpan Pengaturan
              </button>
            </div>
          </form>
        </div>
      </section>

      <!-- Blok Tanda Tangan Resmi (Hanya Saat Cetak) -->
      <section class="print-only mt-10 pt-2">
        <div class="grid grid-cols-2 gap-8 text-center text-xs">
          <div class="mt-4">
            <p>Mengetahui,</p>
            <p class="font-bold">Kepala Sekolah</p>
            <div class="h-16"></div>
            <p id="printPrincipalName" class="font-bold underline">Ilmiati, S.Pd.</p>
            <p id="printPrincipalNip" class="text-slate-600">NIP. ...........................</p>
          </div>
          <div>
            <p>Watopute, <span id="printDate">20 Desember 2026</span></p>
            <p class="font-bold">Guru Kelas <span id="printClassLabel">5</span></p>
            <div class="h-16"></div>
            <p id="printTeacherName" class="font-bold underline">Isrum Sornanto, S.Pd.</p>
            <p id="printTeacherNip" class="text-slate-600">NIP. ...........................</p>
          </div>
        </div>
      </section>

    </main>
  </div>

  <!-- MODAL TAMBAH BAB -->
  <div id="addBabModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/50 backdrop-blur-sm p-4 no-print">
    <div class="bg-white rounded-2xl shadow-xl max-w-md w-full p-6 animate-fade-in">
      <h3 class="text-base font-bold text-slate-800">Tambah BAB Baru</h3>
      <p class="text-xs text-slate-500 mt-1">Lengkapi nama BAB, KKTP, dan tujuan pembelajaran yang diampu.</p>
      <form onsubmit="submitAddBab(event)" class="mt-4 space-y-3">
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Nama / Judul BAB</label>
          <input id="inputBabName" type="text" required="" placeholder="Contoh: BAB 2: Harmoni dalam Ekosistem" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-edu-600">
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">KKTP BAB (0–100)</label>
          <input id="inputBabKktp" type="number" min="0" max="100" value="75" required="" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-edu-600">
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Tujuan Pembelajaran yang Diampu</label>
          <textarea id="inputBabTpDesc" rows="2" placeholder="Contoh: Peserta didik mampu menganalisis hubungan rantai makanan." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm focus:outline-none focus:ring-2 focus:ring-edu-600"></textarea>
        </div>
        <div class="flex gap-2 pt-2">
          <button type="button" onclick="closeAddBabModal()" class="flex-1 px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-sm font-semibold transition">Batal</button>
          <button type="submit" class="flex-1 px-4 py-2 rounded-xl bg-edu-700 hover:bg-edu-800 text-white text-sm font-semibold transition">Tambahkan</button>
        </div>
      </form>
    </div>
  </div>

  <!-- MODAL KONFIRMASI KUSTOM -->
  <div id="confirmModal" class="fixed inset-0 z-50 items-center justify-center bg-slate-900/50 backdrop-blur-sm p-4 no-print hidden">
    <div class="bg-white rounded-2xl shadow-xl max-w-sm w-full p-6 animate-fade-in">
      <div class="w-12 h-12 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center mx-auto mb-3">
        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"></path>
        </svg>
      </div>
      <h3 id="confirmTitle" class="text-base font-bold text-slate-800 text-center">Hapus Ekstrakurikuler?</h3>
      <p id="confirmMessage" class="text-sm text-slate-600 text-center mt-1.5">Hapus "Drum Band" beserta daftar hadirnya?</p>
      <div class="flex gap-2.5 mt-5">
        <button onclick="closeConfirmModal()" class="flex-1 px-4 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-sm font-semibold transition">Batal</button>
        <button id="confirmOkBtn" class="flex-1 px-4 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-sm font-semibold transition">Ya, Lanjutkan</button>
      </div>
    </div>
  </div>

  <!-- TOAST NOTIFIKASI -->
  <div id="toast" class="fixed bottom-5 right-5 z-50 no-print hidden">
    <div id="toastBox" class="px-4 py-3 rounded-xl shadow-lg text-sm font-medium text-white animate-fade-in bg-edu-800">Selamat datang di e-Nilai Kurmer.</div>
  </div>

  <script>
    const LEGACY_STORAGE_KEY_V1 = 'sdn8_watopute_penilaian_kurmer_v1';
    const LEGACY_STORAGE_KEY_V2 = 'sdn8_watopute_penilaian_kurmer_v2';
    const STORAGE_KEY = 'sdn8_watopute_penilaian_kurmer_v3';
    const AUTH_SESSION_KEY = 'sdn8_watopute_auth_unlocked_v1';
    const APP_PASSWORD = '12345';

    const HABITS_LIST = [
      { id: 'bangun_pagi', label: 'Bangun Pagi' },
      { id: 'beribadah', label: 'Beribadah' },
      { id: 'berolahraga', label: 'Berolahraga' },
      { id: 'makan_sehat', label: 'Makan Sehat & Bergizi' },
      { id: 'gemar_belajar', label: 'Gemar Belajar' },
      { id: 'bermasyarakat', label: 'Bermasyarakat' },
      { id: 'tidur_cepat', label: 'Tidur Cepat' }
    ];

    const WORD_RATINGS = ['Sangat Baik', 'Baik', 'Cukup', 'Perlu Bimbingan'];

    // 8 Dimensi Profil Lulusan untuk Penilaian Sikap
    const ATTITUDES_LIST = [
      { id: 'keimanan_ketakwaan', label: 'Keimanan & Ketakwaan' },
      { id: 'kewargaan', label: 'Kewargaan' },
      { id: 'penalaran_kritis', label: 'Penalaran Kritis' },
      { id: 'kreativitas', label: 'Kreativitas' },
      { id: 'kolaborasi', label: 'Kolaborasi' },
      { id: 'kemandirian', label: 'Kemandirian' },
      { id: 'kesehatan', label: 'Kesehatan' },
      { id: 'komunikasi', label: 'Komunikasi' }
    ];

    const KOKU_DIMENSIONS_8 = [
      {
        id: 'keimanan_ketakwaan',
        short: 'Keimanan & Ketakwaan',
        label: '1. Keimanan & Ketakwaan kepada Tuhan YME',
        indicator: 'Mensyukuri ciptaan Tuhan, bersikap jujur, berakhlak mulia, dan peduli terhadap sesama serta lingkungan.'
      },
      {
        id: 'kewargaan',
        short: 'Kewargaan',
        label: '2. Kewargaan',
        indicator: 'Menaati aturan, menghargai keberagaman, menunjukkan integritas, dan berperan aktif dalam kepentingan bersama.'
      },
      {
        id: 'penalaran_kritis',
        short: 'Penalaran Kritis',
        label: '3. Penalaran Kritis',
        indicator: 'Mengidentifikasi masalah/isu, mengolah bukti atau informasi, mengevaluasi hasil, dan menarik kesimpulan logis.'
      },
      {
        id: 'kreativitas',
        short: 'Kreativitas',
        label: '4. Kreativitas',
        indicator: 'Mengembangkan gagasan orisinal, merancang karya/aksi nyata, dan menyesuaikan solusi dengan konteks.'
      },
      {
        id: 'kolaborasi',
        short: 'Kolaborasi',
        label: '5. Kolaborasi',
        indicator: 'Berbagi peran secara adil, bekerja sama dalam kelompok, mengelola perbedaan pendapat, dan menjaga kekompakan.'
      },
      {
        id: 'kemandirian',
        short: 'Kemandirian',
        label: '6. Kemandirian',
        indicator: 'Mengatur waktu & perlengkapan, menyelesaikan tugas sesuai tanggung jawab, serta melakukan refleksi diri.'
      },
      {
        id: 'kesehatan',
        short: 'Kesehatan',
        label: '7. Kesehatan',
        indicator: 'Menjaga kebersihan, keselamatan kerja, dan keseimbangan fisik-mental selama proses projek berlangsung.'
      },
      {
        id: 'komunikasi',
        short: 'Komunikasi',
        label: '8. Komunikasi',
        indicator: 'Menyampaikan gagasan, dokumentasi, dan presentasi hasil projek secara jelas, santun, dan sistematis.'
      }
    ];

    const KOKU_PHASE_CONFIG = {
      A: {
        title: 'FASE A (Kelas 1–2 SD)',
        orientations: [
          'Mengenal dan mengikuti aturan sederhana.',
          'Meniru contoh perilaku positif.',
          'Berpartisipasi dalam kegiatan sederhana.',
          'Berbagi dan bekerja sama dengan teman.',
          'Menyelesaikan tugas dengan bantuan guru.',
          'Mengungkapkan pengalaman melalui gambar, cerita, atau demonstrasi.'
        ],
        workflow: [
          'Mengenali kegiatan dan lingkungan.',
          'Mengamati contoh.',
          'Mengikuti arahan guru.',
          'Melaksanakan kegiatan sederhana.',
          'Menunjukkan hasil.',
          'Melakukan refleksi sederhana.'
        ],
        stageMap: [
          { stage: 'Tahap 1–2: Mengenali & Mengamati', dims: ['keimanan_ketakwaan', 'penalaran_kritis'] },
          { stage: 'Tahap 3–4: Mengikuti Arahan & Melaksanakan', dims: ['kolaborasi', 'kemandirian', 'kreativitas', 'kesehatan'] },
          { stage: 'Tahap 5–6: Menunjukkan Hasil & Refleksi', dims: ['komunikasi', 'kewargaan'] }
        ]
      },
      B: {
        title: 'FASE B (Kelas 3–4 SD)',
        orientations: [
          'Memahami aturan dan tanggung jawab.',
          'Mengemukakan pendapat.',
          'Mengidentifikasi masalah sederhana.',
          'Mengembangkan ide dan solusi.',
          'Membagi tugas dalam kelompok.',
          'Mengelola waktu dan perlengkapan.',
          'Menyampaikan hasil kegiatan.'
        ],
        workflow: [
          'Mengidentifikasi masalah.',
          'Menyusun rencana sederhana.',
          'Mengumpulkan informasi.',
          'Melaksanakan kegiatan secara berkelompok.',
          'Menghasilkan karya atau aksi nyata.',
          'Melakukan evaluasi dan refleksi.'
        ],
        stageMap: [
          { stage: 'Tahap 1–3: Masalah, Rencana & Info', dims: ['penalaran_kritis', 'kreativitas', 'keimanan_ketakwaan'] },
          { stage: 'Tahap 4–5: Kerja Kelompok & Karya Nyata', dims: ['kolaborasi', 'kemandirian', 'kesehatan'] },
          { stage: 'Tahap 6: Evaluasi & Refleksi', dims: ['komunikasi', 'kewargaan'] }
        ]
      },
      C: {
        title: 'FASE C (Kelas 5–6 SD)',
        orientations: [
          'Menunjukkan integritas dan tanggung jawab.',
          'Berpartisipasi aktif dalam masyarakat.',
          'Menganalisis permasalahan berdasarkan bukti.',
          'Mengembangkan solusi kreatif.',
          'Mengelola kerja sama kelompok.',
          'Merencanakan dan mengevaluasi pekerjaan.',
          'Menjaga kesehatan dan keselamatan.',
          'Mempresentasikan hasil secara sistematis.'
        ],
        workflow: [
          'Mengidentifikasi isu atau permasalahan nyata.',
          'Merancang proyek dan pembagian tugas.',
          'Mengumpulkan serta menganalisis informasi.',
          'Melaksanakan proyek dan mendokumentasikan proses.',
          'Menguji dan mengevaluasi hasil.',
          'Mempresentasikan hasil dan melakukan refleksi.'
        ],
        stageMap: [
          { stage: 'Tahap 1–3: Isu Nyata, Rancang & Analisis', dims: ['penalaran_kritis', 'kreativitas', 'keimanan_ketakwaan'] },
          { stage: 'Tahap 4–5: Pelaksanaan, Dokumentasi & Uji', dims: ['kolaborasi', 'kemandirian', 'kesehatan'] },
          { stage: 'Tahap 6: Presentasi & Refleksi', dims: ['komunikasi', 'kewargaan'] }
        ]
      }
    };

    let state = null;
    let currentView = 'dashboard';
    let activeMapelId = null;
    let activeEkskulId = null;
    let activeKokuId = null;
    let confirmCallback = null;
    let sikapPrintMode = 'all'; // 'all' | 'single'

    // Auth Password
    function initAuthLock() {
      const unlocked = sessionStorage.getItem(AUTH_SESSION_KEY) === '1';
      const lockEl = document.getElementById('authLockScreen');
      if (unlocked) {
        lockEl.classList.add('hidden');
      } else {
        lockEl.classList.remove('hidden');
        setTimeout(() => document.getElementById('appPasswordInput')?.focus(), 100);
      }
    }

    function submitAppPassword(e) {
      e.preventDefault();
      const inp = document.getElementById('appPasswordInput');
      const err = document.getElementById('appPasswordError');
      if (inp.value.trim() === APP_PASSWORD) {
        sessionStorage.setItem(AUTH_SESSION_KEY, '1');
        err.classList.add('hidden');
        document.getElementById('authLockScreen').classList.add('hidden');
        inp.value = '';
        showToast('Selamat datang di e-Nilai Kurmer.');
      } else {
        err.classList.remove('hidden');
        inp.focus();
      }
    }

    function lockApp() {
      sessionStorage.removeItem(AUTH_SESSION_KEY);
      document.getElementById('authLockScreen').classList.remove('hidden');
      document.getElementById('appPasswordError').classList.add('hidden');
      document.getElementById('appPasswordInput').value = '';
      document.getElementById('appPasswordInput').focus();
    }

    function numberToWordRating(num) {
      if (num === null || num === undefined || num === '' || Number.isNaN(Number(num))) return 'Baik';
      const v = Number(num);
      if (v >= 85) return 'Sangat Baik';
      if (v >= 75) return 'Baik';
      if (v >= 65) return 'Cukup';
      return 'Perlu Bimbingan';
    }

    function wordRatingToScore(word) {
      if (word === 'Sangat Baik') return 92;
      if (word === 'Baik') return 80;
      if (word === 'Cukup') return 70;
      if (word === 'Perlu Bimbingan') return 55;
      return 80;
    }

    function getWordRatingBadge(word) {
      if (word === 'Sangat Baik') return 'text-emerald-800 bg-emerald-100 border-emerald-200';
      if (word === 'Baik') return 'text-sky-800 bg-sky-100 border-sky-200';
      if (word === 'Cukup') return 'text-amber-800 bg-amber-100 border-amber-200';
      if (word === 'Perlu Bimbingan') return 'text-rose-800 bg-rose-100 border-rose-200';
      return 'text-slate-500 bg-slate-50 border-slate-200';
    }

    function getDefaultState() {
      return {
        settings: {
          schoolName: 'UPTD SD Negeri 8 Watopute',
          className: '5',
          semester: '1 (Ganjil)',
          year: '2026/2027',
          teacherName: 'Isrum Sornanto, S.Pd.Gr',
          teacherNip: '...........................',
          principalName: 'Ilmiati, S.Pd.',
          principalNip: '...........................'
        },
        students: [
          { id: 's1', nis: '0145821001', nama: 'Ahmad Fadil', jk: 'L' },
          { id: 's2', nis: '0145821002', nama: 'Siti Nurhaliza', jk: 'P' },
          { id: 's3', nis: '0145821003', nama: 'La Ode Rizky Pratama', jk: 'L' },
          { id: 's4', nis: '0145821004', nama: 'Wa Ode Aisyah', jk: 'P' },
          { id: 's5', nis: '0145821005', nama: 'Muhammad Alif', jk: 'L' }
        ],
        dailyAttendance: {
          dates: ['2026-11-02', '2026-11-03'],
          records: {
            '2026-11-02': { s1: 'H', s2: 'H', s3: 'I', s4: 'H', s5: 'H' },
            '2026-11-03': { s1: 'H', s2: 'S', s3: 'H', s4: 'H', s5: 'H' }
          }
        },
        subjects: [
          {
            id: 'm1', kode: 'IPAS', nama: 'Ilmu Pengetahuan Alam dan Sosial',
            babs: [
              {
                id: 'b_m1_1', nama: 'BAB 1', kktp: 75,
                tpDesc: 'Mengidentifikasi bagian tumbuhan, fotosintesis, dan perkembangbiakan.',
                tps: [
                  { id: 'tp_m1_1_1', label: 'TP1' },
                  { id: 'tp_m1_1_2', label: 'TP2' },
                  { id: 'tp_m1_1_3', label: 'TP3' }
                ]
              }
            ]
          },
          {
            id: 'm2', kode: 'MTK', nama: 'Matematika',
            babs: [
              {
                id: 'b_m2_1', nama: 'BAB 1', kktp: 75,
                tpDesc: 'Memahami bilangan cacah, operasi hitung, dan kelipatan/faktor.',
                tps: [
                  { id: 'tp_m2_1_1', label: 'TP1' },
                  { id: 'tp_m2_1_2', label: 'TP2' },
                  { id: 'tp_m2_1_3', label: 'TP3' }
                ]
              }
            ]
          },
          {
            id: 'm3', kode: 'BINDO', nama: 'Bahasa Indonesia',
            babs: [
              {
                id: 'b_m3_1', nama: 'BAB 1', kktp: 75,
                tpDesc: 'Menemukan ide pokok teks bacaan dan menulis ringkasan.',
                tps: [
                  { id: 'tp_m3_1_1', label: 'TP1' },
                  { id: 'tp_m3_1_2', label: 'TP2' },
                  { id: 'tp_m3_1_3', label: 'TP3' }
                ]
              }
            ]
          },
          {
            id: 'm4', kode: 'PPKN', nama: 'Pendidikan Pancasila',
            babs: [
              {
                id: 'b_m4_1', nama: 'BAB 1', kktp: 75,
                tpDesc: 'Menerapkan nilai-nilai Pancasila dalam kehidupan sehari-hari.',
                tps: [
                  { id: 'tp_m4_1_1', label: 'TP1' },
                  { id: 'tp_m4_1_2', label: 'TP2' },
                  { id: 'tp_m4_1_3', label: 'TP3' }
                ]
              }
            ]
          },
          {
            id: 'm5', kode: 'SENI', nama: 'Seni Rupa',
            babs: [
              {
                id: 'b_m5_1', nama: 'BAB 1', kktp: 75,
                tpDesc: 'Mengenal prinsip ritme dan menggambar ekspresif.',
                tps: [
                  { id: 'tp_m5_1_1', label: 'TP1' },
                  { id: 'tp_m5_1_2', label: 'TP2' },
                  { id: 'tp_m5_1_3', label: 'TP3' }
                ]
              }
            ]
          },
          {
            id: 'm6', kode: 'KODING', nama: 'Koding',
            babs: [
              {
                id: 'b_m6_1', nama: 'BAB 1', kktp: 75,
                tpDesc: 'Menyusun algoritma dasar dan dekomposisi masalah.',
                tps: [
                  { id: 'tp_m6_1_1', label: 'TP1' },
                  { id: 'tp_m6_1_2', label: 'TP2' },
                  { id: 'tp_m6_1_3', label: 'TP3' }
                ]
              }
            ]
          }
        ],
        scores: {
          s1: { tp_m1_1_1: 88, tp_m1_1_2: 85, tp_m1_1_3: 90, tp_m2_1_1: 82, tp_m2_1_2: 86, tp_m3_1_1: 90 },
          s2: { tp_m1_1_1: 78, tp_m1_1_2: 82, tp_m1_1_3: 80, tp_m2_1_1: 75, tp_m2_1_2: 79, tp_m3_1_1: 84 },
          s3: { tp_m1_1_1: 68, tp_m1_1_2: 72, tp_m1_1_3: 70, tp_m2_1_1: 65, tp_m2_1_2: 68, tp_m3_1_1: 74 },
          s4: { tp_m1_1_1: 92, tp_m1_1_2: 90, tp_m1_1_3: 94, tp_m2_1_1: 88, tp_m2_1_2: 91, tp_m3_1_1: 93 },
          s5: { tp_m1_1_1: 80, tp_m1_1_2: 78, tp_m1_1_3: 84, tp_m2_1_1: 76, tp_m2_1_2: 80, tp_m3_1_1: 82 }
        },
        exams: {
          m1: { s1: { uts: 86, uas: 88 }, s2: { uts: 80, uas: 82 }, s3: { uts: 70, uas: 72 }, s4: { uts: 92, uas: 94 }, s5: { uts: 80, uas: 82 } },
          m2: { s1: { uts: 84, uas: 85 }, s2: { uts: 78, uas: 80 }, s3: { uts: 68, uas: 70 }, s4: { uts: 90, uas: 91 }, s5: { uts: 78, uas: 80 } }
        },
        extracurriculars: [
          { id: 'ek1', name: 'Pramuka', dates: ['2026-08-07', '2026-08-14'] },
          { id: 'ek2', name: 'Drum Band', dates: ['2026-08-08'] },
          { id: 'ek3', name: 'Futsal', dates: ['2026-08-09'] }
        ],
        attendance: {
          ek1: {
            '2026-08-07': { s1: 'H', s2: 'H', s3: 'I', s4: 'H', s5: 'H' },
            '2026-08-14': { s1: 'H', s2: 'S', s3: 'H', s4: 'H', s5: 'H' }
          }
        },
        habits: {
          s1: { bangun_pagi: 'Sangat Baik', beribadah: 'Sangat Baik', berolahraga: 'Sangat Baik', makan_sehat: 'Sangat Baik', gemar_belajar: 'Sangat Baik', bermasyarakat: 'Baik', tidur_cepat: 'Baik' },
          s2: { bangun_pagi: 'Sangat Baik', beribadah: 'Sangat Baik', berolahraga: 'Baik', makan_sehat: 'Sangat Baik', gemar_belajar: 'Sangat Baik', bermasyarakat: 'Baik', tidur_cepat: 'Baik' },
          s3: { bangun_pagi: 'Baik', beribadah: 'Baik', berolahraga: 'Sangat Baik', makan_sehat: 'Baik', gemar_belajar: 'Cukup', bermasyarakat: 'Baik', tidur_cepat: 'Cukup' },
          s4: { bangun_pagi: 'Sangat Baik', beribadah: 'Sangat Baik', berolahraga: 'Sangat Baik', makan_sehat: 'Sangat Baik', gemar_belajar: 'Sangat Baik', bermasyarakat: 'Sangat Baik', tidur_cepat: 'Sangat Baik' },
          s5: { bangun_pagi: 'Baik', beribadah: 'Sangat Baik', berolahraga: 'Baik', makan_sehat: 'Baik', gemar_belajar: 'Baik', bermasyarakat: 'Baik', tidur_cepat: 'Baik' }
        },
        weeklyHabits: {
          '1': {
            s1: { rating: 'Sangat Baik', note: 'Konsisten bangun pagi & sholat berjamaah.' },
            s2: { rating: 'Baik', note: 'Rapi membawa bekal sehat.' },
            s3: { rating: 'Cukup', note: 'Perlu pengingat tidur lebih awal.' },
            s4: { rating: 'Sangat Baik', note: 'Sangat aktif membantu teman.' },
            s5: { rating: 'Baik', note: 'Cukup disiplin di rumah.' }
          }
        },
        attitudes: {
          s1: { aspects: { keimanan_ketakwaan: 'SB', kewargaan: 'BSH', penalaran_kritis: 'SB', kreativitas: 'BSH', kolaborasi: 'SB', kemandirian: 'BSH', kesehatan: 'BSH', komunikasi: 'SB' }, note: '' },
          s2: { aspects: { keimanan_ketakwaan: 'SB', kewargaan: 'BSH', penalaran_kritis: 'BSH', kreativitas: 'SB', kolaborasi: 'SB', kemandirian: 'BSH', kesehatan: 'BSH', komunikasi: 'BSH' }, note: '' },
          s3: { aspects: { keimanan_ketakwaan: 'BSH', kewargaan: 'BSH', penalaran_kritis: 'MB', kreativitas: 'BSH', kolaborasi: 'BSH', kemandirian: 'MB', kesehatan: 'BSH', komunikasi: 'MB' }, note: '' },
          s4: { aspects: { keimanan_ketakwaan: 'SB', kewargaan: 'SB', penalaran_kritis: 'SB', kreativitas: 'SB', kolaborasi: 'SB', kemandirian: 'SB', kesehatan: 'SB', komunikasi: 'SB' }, note: '' },
          s5: { aspects: { keimanan_ketakwaan: 'BSH', kewargaan: 'BSH', penalaran_kritis: 'BSH', kreativitas: 'BSH', kolaborasi: 'SB', kemandirian: 'BSH', kesehatan: 'BSH', komunikasi: 'BSH' }, note: '' }
        },
        attitudeJournals: [
          { id: 'aj1', date: '2026-11-04', studentId: 's1', aspectId: 'kolaborasi', note: 'Datang paling awal dan membantu menyiapkan papan tulis.' },
          { id: 'aj2', date: '2026-11-05', studentId: 's3', aspectId: 'kemandirian', note: 'Menyelesaikan tugas kelompok setelah diarahkan guru.' }
        ],
        cocurricular: [
          {
            id: 'koku1',
            name: 'Projek Kokurikuler Lingkungan Sekolah',
            fase: 'C',
            scores: {}
          }
        ]
      };
    }

    function normalizeState(rawObj) {
      const def = getDefaultState();
      const merged = {
        settings: { ...def.settings, ...(rawObj?.settings || {}) },
        students: Array.isArray(rawObj?.students) ? rawObj.students : def.students,
        dailyAttendance: {
          dates: Array.isArray(rawObj?.dailyAttendance?.dates) ? rawObj.dailyAttendance.dates : def.dailyAttendance.dates,
          records: (rawObj?.dailyAttendance?.records && typeof rawObj.dailyAttendance.records === 'object') ? rawObj.dailyAttendance.records : def.dailyAttendance.records
        },
        subjects: Array.isArray(rawObj?.subjects) ? rawObj.subjects : def.subjects,
        scores: (rawObj?.scores && typeof rawObj.scores === 'object') ? rawObj.scores : {},
        exams: (rawObj?.exams && typeof rawObj.exams === 'object') ? rawObj.exams : def.exams,
        extracurriculars: Array.isArray(rawObj?.extracurriculars) ? rawObj.extracurriculars : def.extracurriculars,
        attendance: (rawObj?.attendance && typeof rawObj.attendance === 'object') ? rawObj.attendance : {},
        habits: {},
        weeklyHabits: (rawObj?.weeklyHabits && typeof rawObj.weeklyHabits === 'object') ? rawObj.weeklyHabits : def.weeklyHabits,
        attitudes: {},
        attitudeJournals: Array.isArray(rawObj?.attitudeJournals) ? rawObj.attitudeJournals : def.attitudeJournals,
        cocurricular: Array.isArray(rawObj?.cocurricular) ? rawObj.cocurricular : def.cocurricular
      };

      merged.subjects = merged.subjects.map(m => ({
        ...m,
        babs: (Array.isArray(m.babs) ? m.babs : []).map(b => ({
          ...b,
          kktp: (b.kktp !== undefined && !Number.isNaN(Number(b.kktp))) ? Number(b.kktp) : 75,
          tpDesc: typeof b.tpDesc === 'string' ? b.tpDesc : '',
          tps: Array.isArray(b.tps) ? b.tps : []
        }))
      }));

      const rawHabits = (rawObj?.habits && typeof rawObj.habits === 'object') ? rawObj.habits : def.habits;
      Object.keys(rawHabits).forEach(stId => {
        merged.habits[stId] = {};
        HABITS_LIST.forEach(h => {
          const val = rawHabits[stId]?.[h.id];
          if (WORD_RATINGS.includes(val)) merged.habits[stId][h.id] = val;
          else if (val !== undefined && val !== '') merged.habits[stId][h.id] = numberToWordRating(val);
          else merged.habits[stId][h.id] = 'Baik';
        });
      });

      // Migrasi attitudes ke 8 dimensi Profil Lulusan
      const rawAtt = (rawObj?.attitudes && typeof rawObj.attitudes === 'object') ? rawObj.attitudes : def.attitudes;
      merged.students.forEach(st => {
        const oldRec = rawAtt[st.id] || {};
        const oldAsp = oldRec.aspects || {};
        const newAsp = {};
        const fallback = oldAsp.gotong_royong || oldAsp.iman_takwa || 'BSH';
        ATTITUDES_LIST.forEach(d => {
          if (oldAsp[d.id]) newAsp[d.id] = oldAsp[d.id];
          else if (d.id === 'keimanan_ketakwaan' && oldAsp.iman_takwa) newAsp[d.id] = oldAsp.iman_takwa;
          else if (d.id === 'kolaborasi' && oldAsp.gotong_royong) newAsp[d.id] = oldAsp.gotong_royong;
          else if (d.id === 'penalaran_kritis' && oldAsp.bernalar_kritis) newAsp[d.id] = oldAsp.bernalar_kritis;
          else if (d.id === 'kreativitas' && oldAsp.kreatif) newAsp[d.id] = oldAsp.kreatif;
          else if (d.id === 'kemandirian' && oldAsp.mandiri) newAsp[d.id] = oldAsp.mandiri;
          else if (d.id === 'kesehatan' && oldAsp.kedisiplinan) newAsp[d.id] = oldAsp.kedisiplinan;
          else newAsp[d.id] = fallback;
        });
        merged.attitudes[st.id] = { aspects: newAsp, note: oldRec.note || '' };
      });

      // Migrasi kokurikuler ke 8 Dimensi Profil Lulusan + Fase + refleksi otomatis
      merged.cocurricular = merged.cocurricular.map(k => {
        const cleanScores = {};
        const rawScores = (k.scores && typeof k.scores === 'object') ? k.scores : {};
        merged.students.forEach(st => {
          const rec = rawScores[st.id] || {};
          const legacyFallback = rec.pelaksanaan || rec.perencanaan || rec.kolaborasi || rec.refleksi || 'Baik';
          const rowObj = { note: rec.note || '' };
          KOKU_DIMENSIONS_8.forEach(d => {
            const val = rec[d.id];
            if (WORD_RATINGS.includes(val)) rowObj[d.id] = val;
            else if (val !== undefined && val !== '') rowObj[d.id] = numberToWordRating(val);
            else rowObj[d.id] = WORD_RATINGS.includes(legacyFallback) ? legacyFallback : 'Baik';
          });
          if (!rowObj.note) {
            rowObj.note = buildAutoKokuReflection(st.nama, k.name, k.fase || 'C', rowObj);
          }
          cleanScores[st.id] = rowObj;
        });
        return {
          id: k.id || ('koku_' + Math.random().toString(36).slice(2, 7)),
          name: k.name || 'Projek Kokurikuler',
          fase: ['A', 'B', 'C'].includes(k.fase) ? k.fase : 'C',
          scores: cleanScores
        };
      });

      return merged;
    }

    function loadState() {
      try {
        const rawV3 = localStorage.getItem(STORAGE_KEY);
        if (rawV3) {
          state = normalizeState(JSON.parse(rawV3));
        } else {
          const rawLegacy = localStorage.getItem(LEGACY_STORAGE_KEY_V2) || localStorage.getItem(LEGACY_STORAGE_KEY_V1);
          if (rawLegacy) {
            state = normalizeState(JSON.parse(rawLegacy));
            saveState();
          } else {
            state = getDefaultState();
            saveState();
          }
        }
      } catch (e) {
        state = getDefaultState();
      }
      if (!activeMapelId && state.subjects.length > 0) activeMapelId = state.subjects[0].id;
      if (!activeEkskulId && state.extracurriculars.length > 0) activeEkskulId = state.extracurriculars[0].id;
      if (!activeKokuId && state.cocurricular.length > 0) activeKokuId = state.cocurricular[0].id;
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (e) {
        showToast('Gagal menyimpan ke localStorage.', 'error');
      }
    }

    function showToast(msg, type = 'success') {
      const el = document.getElementById('toast');
      const box = document.getElementById('toastBox');
      box.textContent = msg;
      box.className = 'px-4 py-3 rounded-xl shadow-lg text-sm font-medium text-white animate-fade-in ' +
        (type === 'error' ? 'bg-rose-600' : type === 'info' ? 'bg-sky-600' : 'bg-edu-800');
      el.classList.remove('hidden');
      clearTimeout(window.__tTimer);
      window.__tTimer = setTimeout(() => el.classList.add('hidden'), 2600);
    }

    function openConfirmModal(title, message, onConfirm) {
      document.getElementById('confirmTitle').textContent = title;
      document.getElementById('confirmMessage').textContent = message;
      confirmCallback = onConfirm;
      const m = document.getElementById('confirmModal');
      m.classList.remove('hidden');
      m.classList.add('flex');
    }

    function closeConfirmModal() {
      confirmCallback = null;
      const m = document.getElementById('confirmModal');
      m.classList.add('hidden');
      m.classList.remove('flex');
    }

    document.getElementById('confirmOkBtn').addEventListener('click', () => {
      if (typeof confirmCallback === 'function') confirmCallback();
      closeConfirmModal();
    });

    function toggleSidebar(open) {
      const sb = document.getElementById('sidebar');
      const ov = document.getElementById('sidebarOverlay');
      if (open) {
        sb.classList.remove('-translate-x-full');
        ov.classList.remove('hidden');
      } else {
        sb.classList.add('-translate-x-full');
        ov.classList.add('hidden');
      }
    }

    const VIEW_META = {
      dashboard: ['Dashboard', 'Ringkasan Penilaian Hasil Belajar Siswa'],
      siswa: ['Data Siswa', 'Kelola daftar siswa Kelas '],
      absensi: ['Absensi Harian', 'Rekap kehadiran harian siswa per tanggal'],
      mapel: ['Tambah Mata Pelajaran', 'Kelola daftar mata pelajaran kurikulum'],
      penilaian: ['Kolom Penilaian Mapel', 'Input nilai BAB, KKTP, TP, UTS, UAS & Ranking'],
      ekskul: ['Ekstrakurikuler & Daftar Hadir', 'Kelola kegiatan ekstrakurikuler dan rekap kehadiran siswa'],
      kebiasaan: ['7 Kebiasaan Anak Indonesia Hebat', 'Penilaian kata & pengisian mingguan guru (Import/Export)'],
      sikap: ['Penilaian Sikap', '8 Dimensi Profil Lulusan, deskripsi otomatis & cetak per siswa'],
      print_sikap_kih: ['Print Sikap & 7 KIH', 'Lembar Penilaian Sikap & 7 Kebiasaan Hebat dalam 1 lembar (Margin 2 cm)'],
      kokurikuler: ['Kokurikuler & Penilaian', 'Penilaian projek kokurikuler & catatan refleksi otomatis'],
      leger: ['Rekap Nilai Akhir (Leger)', 'Gabungan nilai seluruh mata pelajaran & peringkat'],
      laporan: ['Laporan Pendidikan', 'Rekap terintegrasi seluruh menu per siswa'],
      cadangan: ['Cadangan Data', 'Export CSV, Backup JSON & Restore data'],
      pengaturan: ['Pengaturan Sekolah', 'Identitas sekolah, guru kelas & kepala sekolah']
    };

    function navigate(view) {
      currentView = view;
      document.querySelectorAll('.view-section').forEach(s => s.classList.add('hidden'));
      document.getElementById('view-' + view).classList.remove('hidden');

      document.querySelectorAll('.nav-btn').forEach(btn => {
        const active = btn.dataset.nav === view;
        btn.className = 'nav-btn w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-medium transition ' +
          (active ? 'bg-white text-edu-800 shadow-sm font-bold' : 'text-emerald-100 hover:bg-white/10');
      });

      const [title, sub] = VIEW_META[view];
      document.getElementById('pageTitle').textContent = title;
      document.getElementById('pageSubtitle').textContent = view === 'siswa' ? sub + state.settings.className : sub;

      toggleSidebar(false);
      renderCurrentView();
    }

    function renderCurrentView() {
      syncHeaderSchoolInfo();
      if (currentView === 'dashboard') renderDashboard();
      if (currentView === 'siswa') renderStudents();
      if (currentView === 'absensi') renderDailyAttendance();
      if (currentView === 'mapel') renderMapels();
      if (currentView === 'penilaian') renderPenilaian();
      if (currentView === 'ekskul') renderEkskul();
      if (currentView === 'kebiasaan') { renderHabits(); renderWeeklyHabits(); }
      if (currentView === 'sikap') { renderAttitudes(); renderAttitudeJournals(); }
      if (currentView === 'print_sikap_kih') { renderPrintSikapKihPreview(); }
      if (currentView === 'kokurikuler') renderCocurricular();
      if (currentView === 'leger') renderLeger();
      if (currentView === 'laporan') renderLaporanPendidikan();
      if (currentView === 'pengaturan') fillSettingsForm();
    }

    function syncHeaderSchoolInfo() {
      const s = state.settings;
      document.getElementById('sidebarSchoolName').textContent = s.schoolName;
      document.getElementById('sidebarClassInfo').textContent = `Kelas ${s.className} • Sem ${s.semester}`;
      document.getElementById('sidebarYearInfo').textContent = `TA ${s.year}`;

      document.getElementById('printSchoolName').textContent = s.schoolName;
      document.getElementById('printClassLabel').textContent = s.className;
      document.getElementById('printTeacherName').textContent = s.teacherName;
      document.getElementById('printTeacherNip').textContent = 'NIP. ' + (s.teacherNip || '-');
      document.getElementById('printPrincipalName').textContent = s.principalName;
      document.getElementById('printPrincipalNip').textContent = 'NIP. ' + (s.principalNip || '-');
      document.getElementById('printDate').textContent = new Date().toLocaleDateString('id-ID', {
        day: 'numeric', month: 'long', year: 'numeric'
      });
    }

    // Perhitungan Nilai
    function getScore(studentId, tpId) {
      const v = state.scores?.[studentId]?.[tpId];
      return (v === undefined || v === null || v === '') ? null : Number(v);
    }

    function setScore(studentId, tpId, val) {
      if (!state.scores[studentId]) state.scores[studentId] = {};
      if (val === '' || val === null) delete state.scores[studentId][tpId];
      else state.scores[studentId][tpId] = Math.max(0, Math.min(100, Number(val)));
      saveState();
      renderPenilaian();
    }

    function getExamScore(subjectId, studentId, type) {
      const v = state.exams?.[subjectId]?.[studentId]?.[type];
      return (v === undefined || v === null || v === '') ? null : Number(v);
    }

    function setExamScore(subjectId, studentId, type, val) {
      if (!state.exams[subjectId]) state.exams[subjectId] = {};
      if (!state.exams[subjectId][studentId]) state.exams[subjectId][studentId] = {};
      if (val === '' || val === null) delete state.exams[subjectId][studentId][type];
      else state.exams[subjectId][studentId][type] = Math.max(0, Math.min(100, Number(val)));
      saveState();
      renderPenilaian();
    }

    function getBabAvg(studentId, bab) {
      let sum = 0, cnt = 0;
      bab.tps.forEach(tp => {
        const v = getScore(studentId, tp.id);
        if (v !== null && !Number.isNaN(v)) { sum += v; cnt++; }
      });
      return cnt > 0 ? sum / cnt : null;
    }

    function getStudentSubjectTpAvg(studentId, subject) {
      let sum = 0, cnt = 0;
      subject.babs.forEach(bab => {
        bab.tps.forEach(tp => {
          const val = getScore(studentId, tp.id);
          if (val !== null && !Number.isNaN(val)) { sum += val; cnt++; }
        });
      });
      return cnt > 0 ? sum / cnt : null;
    }

    function getStudentSubjectAvg(studentId, subject) {
      const tpAvg = getStudentSubjectTpAvg(studentId, subject);
      const uts = getExamScore(subject.id, studentId, 'uts');
      const uas = getExamScore(subject.id, studentId, 'uas');

      if (uts !== null || uas !== null) {
        let weightedSum = 0;
        let totalWeight = 0;
        if (tpAvg !== null) { weightedSum += tpAvg * 0.6; totalWeight += 0.6; }
        if (uts !== null) { weightedSum += uts * 0.2; totalWeight += 0.2; }
        if (uas !== null) { weightedSum += uas * 0.2; totalWeight += 0.2; }
        return totalWeight > 0 ? weightedSum / totalWeight : null;
      }
      return tpAvg;
    }

    function getSubjectClassAvg(subject) {
      let sum = 0, count = 0;
      state.students.forEach(st => {
        const avg = getStudentSubjectAvg(st.id, subject);
        if (avg !== null) { sum += avg; count++; }
      });
      return count > 0 ? sum / count : null;
    }

    // 1. DASHBOARD
    function renderDashboard() {
      let totalBab = 0, totalTp = 0;
      state.subjects.forEach(m => {
        totalBab += m.babs.length;
        m.babs.forEach(b => totalTp += b.tps.length);
      });

      let sumSubjectAvg = 0, countSubjectAvg = 0;
      const chartData = state.subjects.map(m => {
        const avg = getSubjectClassAvg(m);
        if (avg !== null) { sumSubjectAvg += avg; countSubjectAvg++; }
        return { kode: m.kode, nama: m.nama, avg };
      });

      document.getElementById('dashTotalSiswa').textContent = state.students.length;
      document.getElementById('dashTotalMapel').textContent = state.subjects.length;
      document.getElementById('dashTotalBab').textContent = totalBab;
      document.getElementById('dashTotalTp').textContent = totalTp;
      document.getElementById('dashAvgAll').textContent = countSubjectAvg > 0 ? (sumSubjectAvg / countSubjectAvg).toFixed(1) : '0.0';

      const chartEl = document.getElementById('dashboardChart');
      if (chartData.length === 0) {
        chartEl.innerHTML = '<p class="text-sm text-slate-500">Belum ada mata pelajaran.</p>';
        return;
      }

      chartEl.innerHTML = chartData.map(item => {
        const val = item.avg !== null ? item.avg : 0;
        const color = val >= 85 ? 'bg-emerald-600' : val >= 70 ? 'bg-sky-600' : val > 0 ? 'bg-amber-500' : 'bg-slate-300';
        return `
          <div>
            <div class="flex justify-between text-xs font-semibold mb-1">
              <span class="text-slate-700">${escapeHtml(item.kode)} — <span class="font-normal text-slate-500">${escapeHtml(item.nama)}</span></span>
              <span class="text-slate-800">${item.avg !== null ? item.avg.toFixed(1) : 'Belum dinilai'}</span>
            </div>
            <div class="w-full h-3 bg-slate-100 rounded-full overflow-hidden">
              <div class="h-full ${color} rounded-full transition-all duration-300" style="width: ${Math.min(100, val)}%"></div>
            </div>
          </div>
        `;
      }).join('');
    }

    // 2. DATA SISWA
    function renderStudents() {
      const q = document.getElementById('searchSiswa').value.trim().toLowerCase();
      const list = state.students.filter(s =>
        s.nama.toLowerCase().includes(q) || s.nis.toLowerCase().includes(q)
      );
      document.getElementById('siswaCountLabel').textContent = `${list.length} siswa`;

      const tbody = document.getElementById('siswaTableBody');
      if (list.length === 0) {
        tbody.innerHTML = '<tr><td colspan="5" class="py-8 text-center text-slate-500 text-sm">Tidak ada data siswa.</td></tr>';
        return;
      }

      tbody.innerHTML = list.map((s, i) => `
        <tr class="hover:bg-slate-50 transition">
          <td class="py-3 px-4 text-center text-slate-500">${i + 1}</td>
          <td class="py-3 px-4 font-mono text-xs text-slate-600">${escapeHtml(s.nis)}</td>
          <td class="py-3 px-4 font-semibold text-slate-800">${escapeHtml(s.nama)}</td>
          <td class="py-3 px-4 text-center">${s.jk}</td>
          <td class="py-3 px-4 text-center no-print">
            <div class="inline-flex gap-1.5">
              <button onclick="editStudent('${s.id}')" class="px-2.5 py-1 rounded-lg bg-amber-50 text-amber-700 hover:bg-amber-100 border border-amber-200 text-xs font-semibold">Edit</button>
              <button onclick="deleteStudent('${s.id}')" class="px-2.5 py-1 rounded-lg bg-rose-50 text-rose-700 hover:bg-rose-100 border border-rose-200 text-xs font-semibold">Hapus</button>
            </div>
          </td>
        </tr>
      `).join('');
    }

    function saveStudent(e) {
      e.preventDefault();
      const id = document.getElementById('siswaEditId').value;
      const nis = document.getElementById('siswaNis').value.trim();
      const nama = document.getElementById('siswaNama').value.trim();
      const jk = document.getElementById('siswaJk').value;

      if (id) {
        const idx = state.students.findIndex(s => s.id === id);
        if (idx !== -1) state.students[idx] = { id, nis, nama, jk };
        showToast('Data siswa diperbarui.');
      } else {
        state.students.push({ id: 's_' + Date.now(), nis, nama, jk });
        showToast('Siswa baru ditambahkan.');
      }
      saveState();
      resetStudentForm();
      renderStudents();
    }

    function editStudent(id) {
      const s = state.students.find(x => x.id === id);
      if (!s) return;
      document.getElementById('siswaEditId').value = s.id;
      document.getElementById('siswaNis').value = s.nis;
      document.getElementById('siswaNama').value = s.nama;
      document.getElementById('siswaJk').value = s.jk;
      document.getElementById('siswaFormTitle').textContent = 'Edit Data Siswa';
      document.getElementById('siswaEditBadge').classList.remove('hidden');
      document.getElementById('siswaCancelBtn').classList.remove('hidden');
      document.getElementById('siswaNama').focus();
    }

    function resetStudentForm() {
      document.getElementById('siswaEditId').value = '';
      document.getElementById('siswaNis').value = '';
      document.getElementById('siswaNama').value = '';
      document.getElementById('siswaJk').value = 'L';
      document.getElementById('siswaFormTitle').textContent = 'Tambah Data Siswa';
      document.getElementById('siswaEditBadge').classList.add('hidden');
      document.getElementById('siswaCancelBtn').classList.add('hidden');
    }

    function deleteStudent(id) {
      const s = state.students.find(x => x.id === id);
      if (!s) return;
      openConfirmModal('Hapus Data Siswa?', `Hapus "${s.nama}" beserta seluruh nilainya?`, () => {
        state.students = state.students.filter(x => x.id !== id);
        delete state.scores[id];
        delete state.habits[id];
        delete state.attitudes[id];
        state.attitudeJournals = state.attitudeJournals.filter(j => j.studentId !== id);
        Object.keys(state.dailyAttendance.records || {}).forEach(dt => delete state.dailyAttendance.records[dt][id]);
        Object.keys(state.attendance).forEach(ekId => {
          Object.keys(state.attendance[ekId] || {}).forEach(dt => delete state.attendance[ekId][dt][id]);
        });
        state.cocurricular.forEach(k => { if (k.scores) delete k.scores[id]; });
        saveState();
        renderStudents();
        showToast('Siswa berhasil dihapus.', 'info');
      });
    }

    // 2B. ABSENSI HARIAN
    function addDailyAttendanceDate(e) {
      e.preventDefault();
      const dt = document.getElementById('dailyAbsensiDateInput').value;
      if (!dt) return;
      if (!state.dailyAttendance.dates.includes(dt)) {
        state.dailyAttendance.dates.push(dt);
        state.dailyAttendance.dates.sort();
      }
      if (!state.dailyAttendance.records[dt]) {
        state.dailyAttendance.records[dt] = {};
        state.students.forEach(s => { state.dailyAttendance.records[dt][s.id] = 'H'; });
      }
      saveState();
      renderDailyAttendance(dt);
      showToast(`Tanggal absensi ${dt} ditambahkan.`);
    }

    function setDailyAttendanceStatus(dateStr, studentId, status) {
      if (!state.dailyAttendance.records[dateStr]) state.dailyAttendance.records[dateStr] = {};
      state.dailyAttendance.records[dateStr][studentId] = status;
      saveState();
      renderDailyAttendance(dateStr);
    }

    function markAllDailyPresent() {
      const sel = document.getElementById('selectDailyDate');
      const dt = sel.value;
      if (!dt) return;
      if (!state.dailyAttendance.records[dt]) state.dailyAttendance.records[dt] = {};
      state.students.forEach(s => { state.dailyAttendance.records[dt][s.id] = 'H'; });
      saveState();
      renderDailyAttendance(dt);
      showToast(`Semua siswa ditandai Hadir pada ${dt}.`);
    }

    function deleteDailyDate(dt) {
      openConfirmModal('Hapus Tanggal Absensi?', `Hapus data absensi harian tanggal ${dt}?`, () => {
        state.dailyAttendance.dates = state.dailyAttendance.dates.filter(d => d !== dt);
        delete state.dailyAttendance.records[dt];
        saveState();
        renderDailyAttendance();
        showToast('Tanggal absensi dihapus.', 'info');
      });
    }

    function renderDailyAttendance(preferredDate = null) {
      const dates = state.dailyAttendance.dates || [];
      const sel = document.getElementById('selectDailyDate');
      const currentSelected = preferredDate || sel.value || dates[dates.length - 1] || '';

      sel.innerHTML = dates.length
        ? dates.map(dt => `<option value="${dt}" ${dt === currentSelected ? 'selected' : ''}>${dt}</option>`).join('')
        : '<option value="">Belum ada tanggal</option>';

      const focusDate = sel.value;
      const thead = document.getElementById('dailyAbsensiHead');
      const tbody = document.getElementById('dailyAbsensiBody');

      document.getElementById('printReportTitle').textContent = 'Rekap Absensi Harian Siswa';
      document.getElementById('printReportMeta').textContent = `Kelas ${state.settings.className} • Semester ${state.settings.semester} • Tahun Ajaran ${state.settings.year}`;

      let hRow = `
        <tr class="bg-edu-700 text-white text-xs uppercase font-bold">
          <th class="py-3 px-3 text-center border border-edu-800 w-10">No</th>
          <th class="py-3 px-4 border border-edu-800 min-w-[190px]">Nama Siswa</th>
      `;
      dates.forEach(dt => {
        const isFocus = dt === focusDate;
        hRow += `
          <th class="py-2 px-2 text-center border border-edu-800 min-w-[92px] ${isFocus ? 'bg-edu-900' : ''}">
            <div class="flex flex-col items-center gap-1">
              <span>${escapeHtml(dt)}</span>
              <button onclick="deleteDailyDate('${dt}')" class="no-print px-1.5 py-0.5 rounded bg-rose-500/80 hover:bg-rose-600 text-[10px] text-white">Hapus</button>
            </div>
          </th>
        `;
      });
      hRow += `
          <th class="py-3 px-2 text-center border border-edu-800 bg-edu-800 w-12">H</th>
          <th class="py-3 px-2 text-center border border-edu-800 bg-edu-800 w-12">I</th>
          <th class="py-3 px-2 text-center border border-edu-800 bg-edu-800 w-12">S</th>
          <th class="py-3 px-2 text-center border border-edu-800 bg-edu-800 w-12">A</th>
          <th class="py-3 px-3 text-center border border-edu-800 bg-edu-800 w-20">% Hadir</th>
        </tr>
      `;
      thead.innerHTML = hRow;

      let focusH = 0, focusTotal = state.students.length;
      tbody.innerHTML = state.students.map((st, idx) => {
        let h = 0, iCnt = 0, sCnt = 0, aCnt = 0;
        let cols = `
          <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">${idx + 1}</td>
          <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">${escapeHtml(st.nama)}</td>
        `;
        dates.forEach(dt => {
          const val = state.dailyAttendance.records?.[dt]?.[st.id] || 'H';
          if (val === 'H') h++; else if (val === 'I') iCnt++; else if (val === 'S') sCnt++; else if (val === 'A') aCnt++;
          if (dt === focusDate && val === 'H') focusH++;

          cols += `
            <td class="py-1.5 px-1.5 text-center border border-slate-200 ${dt === focusDate ? 'bg-emerald-50/40' : ''}">
              <select onchange="setDailyAttendanceStatus('${dt}', '${st.id}', this.value)"
                class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="H" ${val === 'H' ? 'selected' : ''}>H</option>
                <option value="I" ${val === 'I' ? 'selected' : ''}>I</option>
                <option value="S" ${val === 'S' ? 'selected' : ''}>S</option>
                <option value="A" ${val === 'A' ? 'selected' : ''}>A</option>
              </select>
            </td>
          `;
        });
        const pct = dates.length > 0 ? ((h / dates.length) * 100).toFixed(0) + '%' : '-';
        cols += `
          <td class="py-2.5 px-2 text-center font-bold text-emerald-700 bg-emerald-50/50 border border-slate-200">${h}</td>
          <td class="py-2.5 px-2 text-center font-semibold text-sky-700 border border-slate-200">${iCnt}</td>
          <td class="py-2.5 px-2 text-center font-semibold text-amber-700 border border-slate-200">${sCnt}</td>
          <td class="py-2.5 px-2 text-center font-semibold text-rose-700 border border-slate-200">${aCnt}</td>
          <td class="py-2.5 px-3 text-center font-bold text-edu-800 bg-edu-50/50 border border-slate-200">${pct}</td>
        `;
        return `<tr class="hover:bg-slate-50/70 transition">${cols}</tr>`;
      }).join('');

      document.getElementById('dailySummaryBadge').textContent = focusDate
        ? `Rekap ${focusDate}: Hadir ${focusH}/${focusTotal} siswa`
        : 'Rekap: -';
    }

    function exportDailyAttendanceCSV() {
      const dates = state.dailyAttendance.dates || [];
      const headers = ['No', 'Nama Siswa', ...dates, 'H', 'I', 'S', 'A', 'Persen Hadir'];
      const rows = state.students.map((st, idx) => {
        let h = 0, iCnt = 0, sCnt = 0, aCnt = 0;
        const vals = dates.map(dt => {
          const v = state.dailyAttendance.records?.[dt]?.[st.id] || 'H';
          if (v === 'H') h++; else if (v === 'I') iCnt++; else if (v === 'S') sCnt++; else if (v === 'A') aCnt++;
          return v;
        });
        const pct = dates.length > 0 ? ((h / dates.length) * 100).toFixed(0) + '%' : '0%';
        return [idx + 1, `"${st.nama.replace(/"/g, '""')}"`, ...vals, h, iCnt, sCnt, aCnt, pct].join(',');
      });
      downloadFile('\uFEFF' + [headers.join(','), ...rows].join('\n'), 'absensi-harian-kelas5.csv', 'text/csv;charset=utf-8;');
      showToast('CSV Absensi Harian diunduh.');
    }

    // 3. MATA PELAJARAN
    function renderMapels() {
      const tbody = document.getElementById('mapelTableBody');
      if (state.subjects.length === 0) {
        tbody.innerHTML = '<tr><td colspan="6" class="py-8 text-center text-slate-500 text-sm">Belum ada mata pelajaran.</td></tr>';
        return;
      }
      tbody.innerHTML = state.subjects.map((m, i) => {
        const tpCount = m.babs.reduce((acc, b) => acc + b.tps.length, 0);
        return `
          <tr class="hover:bg-slate-50 transition">
            <td class="py-3 px-4 text-center text-slate-500">${i + 1}</td>
            <td class="py-3 px-4"><span class="px-2 py-0.5 rounded-md bg-edu-50 text-edu-800 font-bold text-xs border border-edu-200">${escapeHtml(m.kode)}</span></td>
            <td class="py-3 px-4 font-semibold text-slate-800">${escapeHtml(m.nama)}</td>
            <td class="py-3 px-4 text-center">${m.babs.length} BAB</td>
            <td class="py-3 px-4 text-center">${tpCount} TP</td>
            <td class="py-3 px-4 text-center no-print">
              <div class="inline-flex gap-1.5">
                <button onclick="goToPenilaian('${m.id}')" class="px-2.5 py-1 rounded-lg bg-edu-50 text-edu-700 hover:bg-edu-100 border border-edu-200 text-xs font-semibold">Nilai</button>
                <button onclick="editMapel('${m.id}')" class="px-2.5 py-1 rounded-lg bg-amber-50 text-amber-700 hover:bg-amber-100 border border-amber-200 text-xs font-semibold">Edit</button>
                <button onclick="deleteMapel('${m.id}')" class="px-2.5 py-1 rounded-lg bg-rose-50 text-rose-700 hover:bg-rose-100 border border-rose-200 text-xs font-semibold">Hapus</button>
              </div>
            </td>
          </tr>
        `;
      }).join('');
    }

    function goToPenilaian(mapelId) {
      activeMapelId = mapelId;
      navigate('penilaian');
    }

    function saveMapel(e) {
      e.preventDefault();
      const id = document.getElementById('mapelEditId').value;
      const nama = document.getElementById('mapelNama').value.trim();
      const kode = document.getElementById('mapelKode').value.trim().toUpperCase();

      if (id) {
        const idx = state.subjects.findIndex(m => m.id === id);
        if (idx !== -1) { state.subjects[idx].nama = nama; state.subjects[idx].kode = kode; }
        showToast('Mata pelajaran diperbarui.');
      } else {
        const newId = 'm_' + Date.now();
        state.subjects.push({
          id: newId, kode, nama,
          babs: [{
            id: 'b_' + Date.now(), nama: 'BAB 1', kktp: 75, tpDesc: '',
            tps: [
              { id: `tp_${newId}_1`, label: 'TP1' },
              { id: `tp_${newId}_2`, label: 'TP2' },
              { id: `tp_${newId}_3`, label: 'TP3' }
            ]
          }]
        });
        activeMapelId = newId;
        showToast('Mata pelajaran baru ditambahkan.');
      }
      saveState();
      resetMapelForm();
      renderMapels();
    }

    function editMapel(id) {
      const m = state.subjects.find(x => x.id === id);
      if (!m) return;
      document.getElementById('mapelEditId').value = m.id;
      document.getElementById('mapelNama').value = m.nama;
      document.getElementById('mapelKode').value = m.kode;
      document.getElementById('mapelFormTitle').textContent = 'Edit Mata Pelajaran';
      document.getElementById('mapelEditBadge').classList.remove('hidden');
      document.getElementById('mapelCancelBtn').classList.remove('hidden');
      document.getElementById('mapelNama').focus();
    }

    function resetMapelForm() {
      document.getElementById('mapelEditId').value = '';
      document.getElementById('mapelNama').value = '';
      document.getElementById('mapelKode').value = '';
      document.getElementById('mapelFormTitle').textContent = 'Tambah Mata Pelajaran';
      document.getElementById('mapelEditBadge').classList.add('hidden');
      document.getElementById('mapelCancelBtn').classList.add('hidden');
    }

    function deleteMapel(id) {
      const m = state.subjects.find(x => x.id === id);
      if (!m) return;
      openConfirmModal('Hapus Mata Pelajaran?', `Hapus "${m.nama}" beserta seluruh BAB dan TP-nya?`, () => {
        state.subjects = state.subjects.filter(x => x.id !== id);
        if (activeMapelId === id) activeMapelId = state.subjects[0]?.id || null;
        saveState();
        renderMapels();
        showToast('Mata pelajaran dihapus.', 'info');
      });
    }

    // 4. KOLOM PENILAIAN
    function onChangeMapelPenilaian() {
      activeMapelId = document.getElementById('selectMapelPenilaian').value;
      renderPenilaian();
    }

    function getActiveSubject() {
      return state.subjects.find(m => m.id === activeMapelId) || state.subjects[0] || null;
    }

    function updateBabKktp(babId, val) {
      const subject = getActiveSubject();
      const bab = subject?.babs.find(b => b.id === babId);
      if (!bab) return;
      bab.kktp = Math.max(0, Math.min(100, Number(val || 0)));
      saveState();
      renderPenilaian();
    }

    function updateBabTpDesc(babId, val) {
      const subject = getActiveSubject();
      const bab = subject?.babs.find(b => b.id === babId);
      if (!bab) return;
      bab.tpDesc = val;
      saveState();
    }

    function renderPenilaian() {
      const sel = document.getElementById('selectMapelPenilaian');
      sel.innerHTML = state.subjects.map(m =>
        `<option value="${m.id}" ${m.id === activeMapelId ? 'selected' : ''}>${escapeHtml(m.kode)} — ${escapeHtml(m.nama)}</option>`
      ).join('');

      const subject = getActiveSubject();
      const panel = document.getElementById('babTpPanel');
      const thead = document.getElementById('matrixHead');
      const tbody = document.getElementById('matrixBody');

      if (!subject) {
        panel.innerHTML = '';
        thead.innerHTML = '';
        tbody.innerHTML = '<tr><td class="p-8 text-center text-slate-500">Tambahkan mata pelajaran terlebih dahulu.</td></tr>';
        return;
      }

      document.getElementById('printReportTitle').textContent = `Daftar Nilai Mata Pelajaran: ${subject.nama}`;
      document.getElementById('printReportMeta').textContent = `Kelas ${state.settings.className} • Semester ${state.settings.semester} • Tahun Ajaran ${state.settings.year}`;

      panel.innerHTML = `
        <h4 class="text-xs font-bold uppercase tracking-wider text-edu-800">Tujuan Pembelajaran (TP) yang Diampu &amp; KKTP per BAB</h4>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-3">
          ${subject.babs.map(bab => `
            <div class="p-3 rounded-xl border border-slate-200 bg-slate-50/70 space-y-2">
              <div class="flex items-center justify-between gap-2">
                <span class="text-xs font-bold text-slate-800">${escapeHtml(bab.nama)}</span>
                <label class="inline-flex items-center gap-1.5 text-xs font-semibold text-slate-700">
                  <span>KKTP:</span>
                  <input type="number" min="0" max="100" value="${bab.kktp ?? 75}"
                    onchange="updateBabKktp('${bab.id}', this.value)"
                    class="w-16 px-2 py-1 rounded-lg border border-slate-300 bg-white text-center font-bold" />
                </label>
              </div>
              <input type="text" value="${escapeHtml(bab.tpDesc || '')}"
                oninput="updateBabTpDesc('${bab.id}', this.value)"
                placeholder="Tuliskan rumusan TP yang diampu pada ${escapeHtml(bab.nama)}..."
                class="w-full px-3 py-1.5 rounded-lg border border-slate-300 bg-white text-xs" />
            </div>
          `).join('')}
        </div>
      `;

      let row1 = `
        <tr class="bg-edu-700 text-white text-xs uppercase font-bold">
          <th rowspan="2" class="py-3 px-3 text-center border border-edu-800 w-10">NO</th>
          <th rowspan="2" class="py-3 px-4 border border-edu-800 min-w-[190px]">NAMA SISWA</th>
      `;
      subject.babs.forEach(bab => {
        const span = Math.max(1, bab.tps.length) + 1;
        row1 += `
          <th colspan="${span}" class="py-2 px-3 text-center border border-edu-800">
            <div class="flex items-center justify-center gap-1.5 flex-wrap">
              <span>${escapeHtml(bab.nama)} <span class="font-normal text-emerald-100">(KKTP ${bab.kktp ?? 75})</span></span>
              <button onclick="addTp('${bab.id}')" title="Tambah TP di ${escapeHtml(bab.nama)}"
                class="no-print px-1.5 py-0.5 rounded bg-white/20 hover:bg-white/35 text-[10px] font-bold text-white transition">+ TP</button>
              <button onclick="deleteBab('${bab.id}')" title="Hapus ${escapeHtml(bab.nama)}"
                class="no-print px-1.5 py-0.5 rounded bg-rose-500/80 hover:bg-rose-600 text-[10px] font-bold text-white transition">×</button>
            </div>
          </th>
        `;
      });
      row1 += `
          <th rowspan="2" class="py-3 px-2 text-center border border-edu-800 bg-edu-800 w-20">UTS</th>
          <th rowspan="2" class="py-3 px-2 text-center border border-edu-800 bg-edu-800 w-20">UAS</th>
          <th rowspan="2" class="py-3 px-3 text-center border border-edu-800 bg-edu-800 w-24">RATA-RATA</th>
          <th rowspan="2" class="py-3 px-2 text-center border border-edu-800 bg-edu-800 w-20">RANKING</th>
        </tr>
      `;

      let row2 = `<tr class="bg-edu-50 text-edu-900 text-xs font-bold">`;
      subject.babs.forEach(bab => {
        if (bab.tps.length === 0) {
          row2 += `<th class="py-2 px-2 text-center border border-slate-300 text-slate-400 font-normal">Kosong</th>`;
        } else {
          bab.tps.forEach(tp => {
            row2 += `
              <th class="py-2 px-2 text-center border border-slate-300 min-w-[74px]">
                <div class="inline-flex items-center justify-center gap-1">
                  <span>${escapeHtml(tp.label)}</span>
                  <button onclick="deleteTp('${bab.id}', '${tp.id}')" title="Hapus ${escapeHtml(tp.label)}"
                    class="no-print w-4 h-4 rounded-full bg-rose-100 hover:bg-rose-600 hover:text-white text-rose-600 flex items-center justify-center text-[11px] leading-none transition">×</button>
                </div>
              </th>
            `;
          });
        }
        row2 += `<th class="py-2 px-2 text-center border border-slate-300 bg-emerald-100/70 text-edu-900 min-w-[68px]">T / TR</th>`;
      });
      row2 += `</tr>`;
      thead.innerHTML = row1 + row2;

      const ranked = state.students
        .map(st => ({ id: st.id, avg: getStudentSubjectAvg(st.id, subject) }))
        .filter(x => x.avg !== null)
        .sort((a, b) => b.avg - a.avg);
      const rankMap = {};
      ranked.forEach((x, i) => { rankMap[x.id] = i + 1; });

      tbody.innerHTML = state.students.map((st, idx) => {
        const uts = getExamScore(subject.id, st.id, 'uts');
        const uas = getExamScore(subject.id, st.id, 'uas');
        const avg = getStudentSubjectAvg(st.id, subject);
        const rank = rankMap[st.id] ? `#${rankMap[st.id]}` : '-';

        let cells = `
          <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">${idx + 1}</td>
          <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">${escapeHtml(st.nama)}</td>
        `;

        subject.babs.forEach(bab => {
          if (bab.tps.length === 0) {
            cells += `<td class="py-2 px-2 text-center border border-slate-200 text-slate-300">-</td>`;
          } else {
            bab.tps.forEach(tp => {
              const val = getScore(st.id, tp.id);
              cells += `
                <td class="py-1.5 px-1.5 text-center border border-slate-200">
                  <input type="number" min="0" max="100" value="${val !== null ? val : ''}"
                    onchange="setScore('${st.id}', '${tp.id}', this.value)"
                    class="score-input" placeholder="-" />
                </td>
              `;
            });
          }
          const babAvg = getBabAvg(st.id, bab);
          const kktp = bab.kktp ?? 75;
          let badge = '<span class="text-slate-400 text-xs">-</span>';
          if (babAvg !== null) {
            const isT = babAvg >= kktp;
            badge = `<span class="inline-block px-2 py-0.5 rounded-full text-xs font-extrabold ${isT ? 'bg-emerald-100 text-emerald-800' : 'bg-rose-100 text-rose-800'}">${isT ? 'T' : 'TR'}</span>`;
          }
          cells += `<td class="py-2 px-2 text-center border border-slate-200 bg-slate-50/60">${badge}</td>`;
        });

        cells += `
          <td class="py-1.5 px-1.5 text-center border border-slate-200">
            <input type="number" min="0" max="100" value="${uts !== null ? uts : ''}"
              onchange="setExamScore('${subject.id}', '${st.id}', 'uts', this.value)"
              class="score-input" placeholder="-" />
          </td>
          <td class="py-1.5 px-1.5 text-center border border-slate-200">
            <input type="number" min="0" max="100" value="${uas !== null ? uas : ''}"
              onchange="setExamScore('${subject.id}', '${st.id}', 'uas', this.value)"
              class="score-input" placeholder="-" />
          </td>
          <td class="py-2.5 px-3 text-center font-bold text-edu-800 bg-edu-50/50 border border-slate-200">${avg !== null ? avg.toFixed(1) : '-'}</td>
          <td class="py-2.5 px-2 text-center font-extrabold text-slate-800 border border-slate-200">${rank}</td>
        `;
        return `<tr class="hover:bg-slate-50/70 transition">${cells}</tr>`;
      }).join('');
    }

    function openAddBabModal() {
      const subject = getActiveSubject();
      if (!subject) return;
      document.getElementById('inputBabName').value = `BAB ${subject.babs.length + 1}`;
      document.getElementById('inputBabKktp').value = 75;
      document.getElementById('inputBabTpDesc').value = '';
      const m = document.getElementById('addBabModal');
      m.classList.remove('hidden');
      m.classList.add('flex');
      document.getElementById('inputBabName').focus();
    }

    function closeAddBabModal() {
      const m = document.getElementById('addBabModal');
      m.classList.add('hidden');
      m.classList.remove('flex');
    }

    function submitAddBab(e) {
      e.preventDefault();
      const subject = getActiveSubject();
      if (!subject) return;
      const nama = document.getElementById('inputBabName').value.trim();
      const kktp = Math.max(0, Math.min(100, Number(document.getElementById('inputBabKktp').value || 75)));
      const tpDesc = document.getElementById('inputBabTpDesc').value.trim();
      if (!nama) return;
      const babId = 'b_' + Date.now();
      subject.babs.push({
        id: babId, nama, kktp, tpDesc,
        tps: [
          { id: `tp_${babId}_1`, label: 'TP1' },
          { id: `tp_${babId}_2`, label: 'TP2' },
          { id: `tp_${babId}_3`, label: 'TP3' }
        ]
      });
      saveState();
      closeAddBabModal();
      renderPenilaian();
      showToast(`${nama} berhasil ditambahkan.`);
    }

    function deleteBab(babId) {
      const subject = getActiveSubject();
      const bab = subject?.babs.find(b => b.id === babId);
      if (!bab) return;
      openConfirmModal('Hapus BAB?', `Hapus "${bab.nama}" beserta semua kolom TP di dalamnya?`, () => {
        subject.babs = subject.babs.filter(b => b.id !== babId);
        saveState();
        renderPenilaian();
        showToast(`${bab.nama} dihapus.`, 'info');
      });
    }

    function addTp(babId) {
      const subject = getActiveSubject();
      const bab = subject?.babs.find(b => b.id === babId);
      if (!bab) return;
      const nextNum = bab.tps.length + 1;
      bab.tps.push({ id: `tp_${babId}_${Date.now()}`, label: `TP${nextNum}` });
      saveState();
      renderPenilaian();
      showToast(`TP${nextNum} ditambahkan pada ${bab.nama}.`);
    }

    function deleteTp(babId, tpId) {
      const subject = getActiveSubject();
      const bab = subject?.babs.find(b => b.id === babId);
      const tp = bab?.tps.find(t => t.id === tpId);
      if (!tp) return;
      openConfirmModal('Hapus TP?', `Hapus kolom "${tp.label}" dari ${bab.nama}? Nilai pada kolom ini akan terhapus.`, () => {
        bab.tps = bab.tps.filter(t => t.id !== tpId);
        Object.keys(state.scores).forEach(stId => { if (state.scores[stId]) delete state.scores[stId][tpId]; });
        saveState();
        renderPenilaian();
        showToast(`${tp.label} berhasil dihapus.`, 'info');
      });
    }

    // 4B. EKSTRAKURIKULER
    function getActiveEkskul() {
      return state.extracurriculars.find(e => e.id === activeEkskulId) || state.extracurriculars[0] || null;
    }

    function addExtracurricular(e) {
      e.preventDefault();
      const inp = document.getElementById('ekskulNameInput');
      const name = inp.value.trim();
      if (!name) return;
      const id = 'ek_' + Date.now();
      state.extracurriculars.push({ id, name, dates: [] });
      activeEkskulId = id;
      inp.value = '';
      saveState();
      renderEkskul();
      showToast(`Ekstrakurikuler "${name}" ditambahkan.`);
    }

    function onChangeEkskul() {
      activeEkskulId = document.getElementById('selectEkskul').value;
      renderEkskul();
    }

    function deleteActiveEkskul() {
      const ek = getActiveEkskul();
      if (!ek) return;
      openConfirmModal('Hapus Ekstrakurikuler?', `Hapus "${ek.name}" beserta daftar hadirnya?`, () => {
        state.extracurriculars = state.extracurriculars.filter(x => x.id !== ek.id);
        delete state.attendance[ek.id];
        activeEkskulId = state.extracurriculars[0]?.id || null;
        saveState();
        renderEkskul();
        showToast('Ekstrakurikuler dihapus.', 'info');
      });
    }

    function addAttendanceDate(e) {
      e.preventDefault();
      const ek = getActiveEkskul();
      if (!ek) return showToast('Tambahkan kegiatan ekstrakurikuler terlebih dahulu.', 'error');
      const dt = document.getElementById('ekskulDateInput').value;
      if (!dt) return;
      if (ek.dates.includes(dt)) return showToast('Tanggal tersebut sudah ada.', 'info');
      ek.dates.push(dt);
      ek.dates.sort();
      saveState();
      renderEkskul();
      showToast(`Tanggal ${dt} ditambahkan.`);
    }

    function deleteAttendanceDate(dt) {
      const ek = getActiveEkskul();
      if (!ek) return;
      openConfirmModal('Hapus Tanggal?', `Hapus tanggal pertemuan ${dt} dari ${ek.name}?`, () => {
        ek.dates = ek.dates.filter(d => d !== dt);
        if (state.attendance[ek.id]) delete state.attendance[ek.id][dt];
        saveState();
        renderEkskul();
        showToast('Tanggal pertemuan dihapus.', 'info');
      });
    }

    function setAttendanceStatus(ekId, dateStr, studentId, status) {
      if (!state.attendance[ekId]) state.attendance[ekId] = {};
      if (!state.attendance[ekId][dateStr]) state.attendance[ekId][dateStr] = {};
      state.attendance[ekId][dateStr][studentId] = status;
      saveState();
      renderEkskul();
    }

    function renderEkskul() {
      const sel = document.getElementById('selectEkskul');
      sel.innerHTML = state.extracurriculars.map(ek =>
        `<option value="${ek.id}" ${ek.id === activeEkskulId ? 'selected' : ''}>${escapeHtml(ek.name)}</option>`
      ).join('');

      const ek = getActiveEkskul();
      const thead = document.getElementById('ekskulHead');
      const tbody = document.getElementById('ekskulBody');

      if (!ek) {
        thead.innerHTML = '';
        tbody.innerHTML = '<tr><td class="p-8 text-center text-slate-500">Belum ada kegiatan ekstrakurikuler.</td></tr>';
        return;
      }

      document.getElementById('printReportTitle').textContent = `Daftar Hadir Ekstrakurikuler: ${ek.name}`;
      document.getElementById('printReportMeta').textContent = `Kelas ${state.settings.className} • Semester ${state.settings.semester} • Tahun Ajaran ${state.settings.year}`;

      let hRow = `
        <tr class="bg-edu-700 text-white text-xs uppercase font-bold">
          <th class="py-3 px-3 text-center border border-edu-800 w-10">No</th>
          <th class="py-3 px-4 border border-edu-800 min-w-[190px]">Nama Siswa</th>
      `;
      ek.dates.forEach(dt => {
        hRow += `
          <th class="py-2 px-2 text-center border border-edu-800 min-w-[92px]">
            <div class="flex flex-col items-center gap-1">
              <span>${escapeHtml(dt)}</span>
              <button onclick="deleteAttendanceDate('${dt}')" class="no-print px-1.5 py-0.5 rounded bg-rose-500/80 hover:bg-rose-600 text-[10px] text-white">Hapus</button>
            </div>
          </th>
        `;
      });
      hRow += `
          <th class="py-3 px-2 text-center border border-edu-800 bg-edu-800 w-12">H</th>
          <th class="py-3 px-2 text-center border border-edu-800 bg-edu-800 w-12">I</th>
          <th class="py-3 px-2 text-center border border-edu-800 bg-edu-800 w-12">S</th>
          <th class="py-3 px-2 text-center border border-edu-800 bg-edu-800 w-12">A</th>
          <th class="py-3 px-3 text-center border border-edu-800 bg-edu-800 w-20">% Hadir</th>
        </tr>
      `;
      thead.innerHTML = hRow;

      tbody.innerHTML = state.students.map((st, idx) => {
        let h = 0, iCnt = 0, sCnt = 0, aCnt = 0;
        let cols = `
          <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">${idx + 1}</td>
          <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">${escapeHtml(st.nama)}</td>
        `;
        ek.dates.forEach(dt => {
          const val = state.attendance?.[ek.id]?.[dt]?.[st.id] || 'H';
          if (val === 'H') h++; else if (val === 'I') iCnt++; else if (val === 'S') sCnt++; else if (val === 'A') aCnt++;
          cols += `
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttendanceStatus('${ek.id}', '${dt}', '${st.id}', this.value)"
                class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="H" ${val === 'H' ? 'selected' : ''}>H</option>
                <option value="I" ${val === 'I' ? 'selected' : ''}>I</option>
                <option value="S" ${val === 'S' ? 'selected' : ''}>S</option>
                <option value="A" ${val === 'A' ? 'selected' : ''}>A</option>
              </select>
            </td>
          `;
        });
        const pct = ek.dates.length > 0 ? ((h / ek.dates.length) * 100).toFixed(0) + '%' : '-';
        cols += `
          <td class="py-2.5 px-2 text-center font-bold text-emerald-700 bg-emerald-50/50 border border-slate-200">${h}</td>
          <td class="py-2.5 px-2 text-center font-semibold text-sky-700 border border-slate-200">${iCnt}</td>
          <td class="py-2.5 px-2 text-center font-semibold text-amber-700 border border-slate-200">${sCnt}</td>
          <td class="py-2.5 px-2 text-center font-semibold text-rose-700 border border-slate-200">${aCnt}</td>
          <td class="py-2.5 px-3 text-center font-bold text-edu-800 bg-edu-50/50 border border-slate-200">${pct}</td>
        `;
        return `<tr class="hover:bg-slate-50/70 transition">${cols}</tr>`;
      }).join('');
    }

    // 4C. 7 KEBIASAAN ANAK INDONESIA HEBAT
    function setHabitRating(studentId, habitId, val) {
      if (!state.habits[studentId]) state.habits[studentId] = {};
      state.habits[studentId][habitId] = val;
      saveState();
      updateHabitRow(studentId);
    }

    function getStudentHabitSummary(studentId) {
      const rec = state.habits?.[studentId] || {};
      let sum = 0, cnt = 0;
      HABITS_LIST.forEach(h => {
        sum += wordRatingToScore(rec[h.id] || 'Baik');
        cnt++;
      });
      return numberToWordRating(cnt > 0 ? sum / cnt : 80);
    }

    function updateHabitRow(studentId) {
      const pred = getStudentHabitSummary(studentId);
      const el = document.getElementById('hab_pred_' + studentId);
      if (el) el.innerHTML = `<span class="inline-block px-2.5 py-0.5 rounded-full text-[11px] font-semibold border ${getWordRatingBadge(pred)}">${pred}</span>`;
    }

    function renderHabits() {
      document.getElementById('printReportTitle').textContent = 'Implementasi 7 Kebiasaan Anak Indonesia Hebat';
      document.getElementById('printReportMeta').textContent = `Kelas ${state.settings.className} • Semester ${state.settings.semester} • Tahun Ajaran ${state.settings.year}`;

      const thead = document.getElementById('kebiasaanHead');
      const tbody = document.getElementById('kebiasaanBody');

      thead.innerHTML = `
        <tr class="bg-edu-700 text-white text-xs uppercase font-bold">
          <th class="py-3 px-3 text-center border border-edu-800 w-10">No</th>
          <th class="py-3 px-4 border border-edu-800 min-w-[180px]">Nama Siswa</th>
          ${HABITS_LIST.map(h => `<th class="py-3 px-2 text-center border border-edu-800 min-w-[125px]">${escapeHtml(h.label)}</th>`).join('')}
          <th class="py-3 px-3 text-center border border-edu-800 bg-edu-800 min-w-[140px]">Predikat</th>
        </tr>
      `;

      tbody.innerHTML = state.students.map((st, idx) => {
        if (!state.habits[st.id]) state.habits[st.id] = {};
        const cells = HABITS_LIST.map(h => {
          const val = state.habits[st.id][h.id] || 'Baik';
          return `
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setHabitRating('${st.id}', '${h.id}', this.value)"
                class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                ${WORD_RATINGS.map(w => `<option value="${w}" ${val === w ? 'selected' : ''}>${w}</option>`).join('')}
              </select>
            </td>
          `;
        }).join('');

        const pred = getStudentHabitSummary(st.id);
        return `
          <tr class="hover:bg-slate-50/70 transition">
            <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">${idx + 1}</td>
            <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">${escapeHtml(st.nama)}</td>
            ${cells}
            <td id="hab_pred_${st.id}" class="py-2.5 px-3 text-center border border-slate-200">
              <span class="inline-block px-2.5 py-0.5 rounded-full text-[11px] font-semibold border ${getWordRatingBadge(pred)}">${pred}</span>
            </td>
          </tr>
        `;
      }).join('');
    }

    function setWeeklyHabit(week, studentId, field, value) {
      if (!state.weeklyHabits[week]) state.weeklyHabits[week] = {};
      if (!state.weeklyHabits[week][studentId]) state.weeklyHabits[week][studentId] = { rating: 'Baik', note: '' };
      state.weeklyHabits[week][studentId][field] = value;
      saveState();
    }

    function renderWeeklyHabits() {
      const week = document.getElementById('selectHabitWeek').value || '1';
      const thead = document.getElementById('weeklyHabitsHead');
      const tbody = document.getElementById('weeklyHabitsBody');

      thead.innerHTML = `
        <tr class="bg-slate-100 text-slate-700 text-xs uppercase font-bold">
          <th class="py-2.5 px-3 text-center w-12">No</th>
          <th class="py-2.5 px-4 min-w-[180px]">Nama Siswa</th>
          <th class="py-2.5 px-3 w-44">Capaian Mingguan</th>
          <th class="py-2.5 px-3">Catatan / Evaluasi Mingguan Guru</th>
        </tr>
      `;

      tbody.innerHTML = state.students.map((st, idx) => {
        const rec = state.weeklyHabits?.[week]?.[st.id] || { rating: 'Baik', note: '' };
        return `
          <tr>
            <td class="py-2 px-3 text-center text-slate-500">${idx + 1}</td>
            <td class="py-2 px-4 font-semibold text-slate-800">${escapeHtml(st.nama)}</td>
            <td class="py-2 px-3">
              <select onchange="setWeeklyHabit('${week}', '${st.id}', 'rating', this.value)"
                class="print-clean-input px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs font-semibold bg-white">
                ${WORD_RATINGS.map(w => `<option value="${w}" ${rec.rating === w ? 'selected' : ''}>${w}</option>`).join('')}
              </select>
            </td>
            <td class="py-2 px-3">
              <input type="text" value="${escapeHtml(rec.note || '')}"
                oninput="setWeeklyHabit('${week}', '${st.id}', 'note', this.value)"
                placeholder="Catatan kegiatan mingguan..."
                class="print-clean-input w-full px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs" />
            </td>
          </tr>
        `;
      }).join('');
    }

    function syncHabitsFromWeekly() {
      const week = document.getElementById('selectHabitWeek').value || '1';
      const weekData = state.weeklyHabits?.[week] || {};
      state.students.forEach(st => {
        const rating = weekData[st.id]?.rating;
        if (WORD_RATINGS.includes(rating)) {
          if (!state.habits[st.id]) state.habits[st.id] = {};
          HABITS_LIST.forEach(h => { state.habits[st.id][h.id] = rating; });
        }
      });
      saveState();
      renderHabits();
      showToast(`Lembar penilaian disinkronkan dari Minggu ${week}.`);
    }

    function exportHabitsCSV() {
      const headers = ['NIS', 'Nama Siswa', ...HABITS_LIST.map(h => `"${h.label}"`), 'Predikat'];
      const rows = state.students.map(st => {
        const rec = state.habits?.[st.id] || {};
        const vals = HABITS_LIST.map(h => `"${rec[h.id] || 'Baik'}"`);
        return [`"${st.nis}"`, `"${st.nama.replace(/"/g, '""')}"`, ...vals, `"${getStudentHabitSummary(st.id)}"`].join(',');
      });
      downloadFile('\uFEFF' + [headers.join(','), ...rows].join('\n'), '7-kebiasaan-anak-indonesia-hebat.csv', 'text/csv;charset=utf-8;');
      showToast('CSV 7 Kebiasaan diunduh.');
    }

    function importHabitsCSV(e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = ev => {
        try {
          const lines = ev.target.result.split(/\r?\n/).filter(l => l.trim());
          if (lines.length < 2) throw new Error('Empty');
          for (let i = 1; i < lines.length; i++) {
            const cols = lines[i].split(',').map(c => c.replace(/^"|"$/g, '').trim());
            const nis = cols[0];
            const nama = (cols[1] || '').toLowerCase();
            const student = state.students.find(s => s.nis === nis || s.nama.toLowerCase() === nama);
            if (!student) continue;
            if (!state.habits[student.id]) state.habits[student.id] = {};
            HABITS_LIST.forEach((h, idx) => {
              const val = cols[2 + idx];
              if (WORD_RATINGS.includes(val)) state.habits[student.id][h.id] = val;
            });
          }
          saveState();
          renderHabits();
          showToast('Data 7 Kebiasaan berhasil diimpor dari CSV.');
        } catch (err) {
          showToast('Format CSV 7 Kebiasaan tidak valid.', 'error');
        } finally {
          e.target.value = '';
        }
      };
      reader.readAsText(file);
    }

    // 4D. PENILAIAN SIKAP (8 PROFIL LULUSAN + DESKRIPSI OTOMATIS + PRINT PER SISWA)
    function buildAutoAttitudeDescription(studentName, aspects) {
      const sb = [], bsh = [], mb = [], pb = [];
      ATTITUDES_LIST.forEach(a => {
        const v = aspects?.[a.id] || 'BSH';
        if (v === 'SB') sb.push(a.label);
        else if (v === 'BSH') bsh.push(a.label);
        else if (v === 'MB') mb.push(a.label);
        else if (v === 'PB') pb.push(a.label);
      });

      const parts = [];
      if (sb.length) parts.push(`sangat berkembang pada dimensi ${sb.join(', ')}`);
      if (bsh.length) parts.push(`berkembang sesuai harapan pada ${bsh.join(', ')}`);
      if (mb.length) parts.push(`mulai berkembang pada ${mb.join(', ')}`);
      if (pb.length) parts.push(`perlu bimbingan pada ${pb.join(', ')}`);

      return `${studentName} ${parts.join('; ')}.`;
    }

    function getStudentAttitudeDescription(studentId) {
      const st = state.students.find(s => s.id === studentId);
      const rec = state.attitudes?.[studentId] || { aspects: {}, note: '' };
      return buildAutoAttitudeDescription(st?.nama || 'Siswa', rec.aspects || {});
    }

    function setAttitudeAspect(studentId, aspectId, val) {
      if (!state.attitudes[studentId]) state.attitudes[studentId] = { aspects: {}, note: '' };
      if (!state.attitudes[studentId].aspects) state.attitudes[studentId].aspects = {};
      state.attitudes[studentId].aspects[aspectId] = val;
      state.attitudes[studentId].note = getStudentAttitudeDescription(studentId);
      saveState();
      const descEl = document.getElementById('sikap_desc_' + studentId);
      if (descEl) descEl.textContent = state.attitudes[studentId].note;
      buildSikapPrintSheets();
    }

    function renderAttitudes() {
      document.getElementById('printReportTitle').textContent = 'Lembar Penilaian Sikap (8 Dimensi Profil Lulusan)';
      document.getElementById('printReportMeta').textContent = `Kelas ${state.settings.className} • Semester ${state.settings.semester} • Tahun Ajaran ${state.settings.year}`;

      const printSel = document.getElementById('selectPrintStudentSikap');
      const prevSel = printSel.value;
      printSel.innerHTML = state.students.map(s => `<option value="${s.id}" ${s.id === prevSel ? 'selected' : ''}>${escapeHtml(s.nama)}</option>`).join('');

      const thead = document.getElementById('sikapHead');
      const tbody = document.getElementById('sikapBody');

      thead.innerHTML = `
        <tr class="bg-edu-700 text-white text-xs uppercase font-bold">
          <th class="py-3 px-3 text-center border border-edu-800 w-10">No</th>
          <th class="py-3 px-4 border border-edu-800 min-w-[170px]">Nama Siswa</th>
          ${ATTITUDES_LIST.map(a => `<th class="py-3 px-2 text-center border border-edu-800 min-w-[105px]">${escapeHtml(a.label)}</th>`).join('')}
          <th class="py-3 px-3 border border-edu-800 bg-edu-800 min-w-[260px]">Deskripsi Sikap Otomatis</th>
          <th class="py-3 px-2 text-center border border-edu-800 bg-edu-800 w-24 no-print">Print</th>
        </tr>
      `;

      tbody.innerHTML = state.students.map((st, idx) => {
        if (!state.attitudes[st.id]) state.attitudes[st.id] = { aspects: {}, note: '' };
        const aspects = state.attitudes[st.id].aspects || {};
        const autoDesc = buildAutoAttitudeDescription(st.nama, aspects);
        state.attitudes[st.id].note = autoDesc;

        const cells = ATTITUDES_LIST.map(a => {
          const val = aspects[a.id] || 'BSH';
          return `
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setAttitudeAspect('${st.id}', '${a.id}', this.value)"
                class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-bold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                <option value="SB" ${val === 'SB' ? 'selected' : ''}>SB</option>
                <option value="BSH" ${val === 'BSH' ? 'selected' : ''}>BSH</option>
                <option value="MB" ${val === 'MB' ? 'selected' : ''}>MB</option>
                <option value="PB" ${val === 'PB' ? 'selected' : ''}>PB</option>
              </select>
            </td>
          `;
        }).join('');

        return `
          <tr class="hover:bg-slate-50/70 transition">
            <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">${idx + 1}</td>
            <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">${escapeHtml(st.nama)}</td>
            ${cells}
            <td id="sikap_desc_${st.id}" class="py-2 px-3 text-xs text-slate-700 border border-slate-200 bg-slate-50/60">${escapeHtml(autoDesc)}</td>
            <td class="py-2 px-2 text-center border border-slate-200 no-print">
              <button onclick="printSingleStudentAttitude('${st.id}')" class="px-2.5 py-1 rounded-lg bg-edu-50 hover:bg-edu-100 text-edu-800 border border-edu-200 text-xs font-semibold">Print</button>
            </td>
          </tr>
        `;
      }).join('');

      saveState();
      buildSikapPrintSheets();
    }

    function buildSikapPrintSheets(targetStudentId = null) {
      const container = document.getElementById('sikapPrintContainer');
      if (!container) return;
      const list = targetStudentId
        ? state.students.filter(s => s.id === targetStudentId)
        : state.students;

      container.innerHTML = list.map((st, idx) => {
        const rec = state.attitudes?.[st.id] || { aspects: {}, note: '' };
        const aspects = rec.aspects || {};
        const desc = buildAutoAttitudeDescription(st.nama, aspects);
        const journals = state.attitudeJournals.filter(j => j.studentId === st.id).slice(0, 5);

        return `
          <div class="student-print-sheet border border-slate-700 rounded-lg p-4 bg-white">
            <div class="flex justify-between items-start border-b border-slate-400 pb-2 mb-3 text-xs">
              <div>
                <p class="font-bold uppercase">Lembar Penilaian Sikap Siswa (8 Dimensi Profil Lulusan)</p>
                <p>Nama Siswa: <strong>${escapeHtml(st.nama)}</strong> • NIS/NISN: <strong>${escapeHtml(st.nis)}</strong> • L/P: <strong>${st.jk}</strong></p>
              </div>
              <div class="text-right">
                <p>Kelas ${escapeHtml(state.settings.className)} • Sem ${escapeHtml(state.settings.semester)}</p>
                <p>TA ${escapeHtml(state.settings.year)}</p>
              </div>
            </div>

            <table class="w-full text-xs border-collapse mb-3">
              <thead>
                <tr class="bg-emerald-50">
                  <th class="w-10 text-center">No</th>
                  <th>Dimensi Profil Lulusan</th>
                  <th class="w-24 text-center">Predikat</th>
                </tr>
              </thead>
              <tbody>
                ${ATTITUDES_LIST.map((a, i) => `
                  <tr>
                    <td class="text-center">${i + 1}</td>
                    <td>${escapeHtml(a.label)}</td>
                    <td class="text-center font-bold">${escapeHtml(aspects[a.id] || 'BSH')}</td>
                  </tr>
                `).join('')}
              </tbody>
            </table>

            <div class="p-2.5 bg-slate-50 border border-slate-300 rounded text-xs mb-3">
              <p class="font-bold">Deskripsi Sikap Otomatis:</p>
              <p class="mt-0.5">${escapeHtml(desc)}</p>
            </div>

            ${journals.length ? `
              <div class="text-xs">
                <p class="font-bold mb-1">Catatan Kejadian / Perilaku Terkait:</p>
                <ul class="list-disc pl-5 space-y-0.5">
                  ${journals.map(j => `<li>[${escapeHtml(j.date)}] ${escapeHtml(j.note)}</li>`).join('')}
                </ul>
              </div>
            ` : ''}
          </div>
        `;
      }).join('');
    }

    function printSingleStudentAttitude(studentId = null) {
      const id = studentId || document.getElementById('selectPrintStudentSikap').value;
      if (!id) return;
      sikapPrintMode = 'single';
      buildSikapPrintSheets(id);
      syncHeaderSchoolInfo();
      document.getElementById('printReportTitle').textContent = 'Lembar Penilaian Sikap Siswa';
      window.print();
    }

    function printAllStudentsAttitude() {
      sikapPrintMode = 'all';
      buildSikapPrintSheets(null);
      syncHeaderSchoolInfo();
      document.getElementById('printReportTitle').textContent = 'Lembar Penilaian Sikap Seluruh Siswa';
      window.print();
    }

    function addAttitudeJournal(e) {
      e.preventDefault();
      const date = document.getElementById('journalDate').value;
      const studentId = document.getElementById('journalStudent').value;
      const aspectId = document.getElementById('journalAspect').value;
      const note = document.getElementById('journalNote').value.trim();
      if (!date || !studentId || !note) return;

      state.attitudeJournals.unshift({ id: 'aj_' + Date.now(), date, studentId, aspectId, note });
      document.getElementById('journalNote').value = '';
      saveState();
      renderAttitudeJournals();
      buildSikapPrintSheets(sikapPrintMode === 'single' ? document.getElementById('selectPrintStudentSikap').value : null);
      showToast('Catatan harian guru ditambahkan.');
    }

    function deleteAttitudeJournal(id) {
      state.attitudeJournals = state.attitudeJournals.filter(j => j.id !== id);
      saveState();
      renderAttitudeJournals();
      showToast('Catatan harian dihapus.', 'info');
    }

    function renderAttitudeJournals() {
      const selStudent = document.getElementById('journalStudent');
      const selAspect = document.getElementById('journalAspect');
      const dateInp = document.getElementById('journalDate');
      if (!dateInp.value) dateInp.value = new Date().toISOString().slice(0, 10);

      selStudent.innerHTML = state.students.map(s => `<option value="${s.id}">${escapeHtml(s.nama)}</option>`).join('');
      selAspect.innerHTML = ATTITUDES_LIST.map(a => `<option value="${a.id}">${escapeHtml(a.label)}</option>`).join('');

      const tbody = document.getElementById('attitudeJournalBody');
      if (!state.attitudeJournals.length) {
        tbody.innerHTML = '<tr><td colspan="5" class="py-6 text-center text-slate-500 text-xs">Belum ada catatan harian guru.</td></tr>';
        return;
      }

      tbody.innerHTML = state.attitudeJournals.map(j => {
        const st = state.students.find(s => s.id === j.studentId);
        const asp = ATTITUDES_LIST.find(a => a.id === j.aspectId);
        return `
          <tr>
            <td class="py-2 px-3 font-mono text-xs text-slate-600">${escapeHtml(j.date)}</td>
            <td class="py-2 px-3 font-semibold text-slate-800">${escapeHtml(st?.nama || '-')}</td>
            <td class="py-2 px-3 text-xs font-semibold text-edu-800">${escapeHtml(asp?.label || j.aspectId)}</td>
            <td class="py-2 px-3 text-xs text-slate-700">${escapeHtml(j.note)}</td>
            <td class="py-2 px-3 text-center">
              <button onclick="deleteAttitudeJournal('${j.id}')" class="px-2 py-1 rounded bg-rose-50 text-rose-700 hover:bg-rose-100 text-xs font-semibold">Hapus</button>
            </td>
          </tr>
        `;
      }).join('');
    }

    // 4E. KOKURIKULER + REFLEKSI OTOMATIS
    function buildAutoKokuReflection(studentName, projectName, fase, recObj) {
      const sb = [], baik = [], cukup = [], pb = [];
      KOKU_DIMENSIONS_8.forEach(d => {
        const v = recObj?.[d.id] || 'Baik';
        if (v === 'Sangat Baik') sb.push(d.short);
        else if (v === 'Baik') baik.push(d.short);
        else if (v === 'Cukup') cukup.push(d.short);
        else pb.push(d.short);
      });

      const parts = [];
      if (sb.length) parts.push(`menunjukkan capaian sangat baik pada ${sb.join(', ')}`);
      if (baik.length) parts.push(`terlibat aktif pada ${baik.join(', ')}`);
      if (cukup.length) parts.push(`perlu penguatan pada ${cukup.join(', ')}`);
      if (pb.length) parts.push(`memerlukan pendampingan intensif pada ${pb.join(', ')}`);

      return `Pada projek "${projectName}" (Fase ${fase}), ${studentName} ${parts.join('; ')}.`;
    }

    function getActiveKoku() {
      return state.cocurricular.find(k => k.id === activeKokuId) || state.cocurricular[0] || null;
    }

    function addCocurricular(e) {
      e.preventDefault();
      const inp = document.getElementById('kokuNameInput');
      const name = inp.value.trim();
      const faseSel = document.getElementById('selectKokuFase');
      const fase = ['A', 'B', 'C'].includes(faseSel?.value) ? faseSel.value : 'C';
      if (!name) return;
      const id = 'koku_' + Date.now();
      const scores = {};
      state.students.forEach(st => {
        const row = {};
        KOKU_DIMENSIONS_8.forEach(d => { row[d.id] = 'Baik'; });
        row.note = buildAutoKokuReflection(st.nama, name, fase, row);
        scores[st.id] = row;
      });
      state.cocurricular.push({ id, name, fase, scores });
      activeKokuId = id;
      inp.value = '';
      saveState();
      renderCocurricular();
      showToast(`Projek kokurikuler "${name}" (Fase ${fase}) ditambahkan.`);
    }

    function onChangeKoku() {
      activeKokuId = document.getElementById('selectKoku').value;
      renderCocurricular();
    }

    function onChangeKokuFase() {
      const k = getActiveKoku();
      const fase = document.getElementById('selectKokuFase').value;
      if (k && ['A', 'B', 'C'].includes(fase)) {
        k.fase = fase;
        state.students.forEach(st => {
          if (!k.scores[st.id]) k.scores[st.id] = { note: '' };
          k.scores[st.id].note = buildAutoKokuReflection(st.nama, k.name, fase, k.scores[st.id]);
        });
        saveState();
      }
      renderCocurricular();
    }

    function deleteActiveKoku() {
      const k = getActiveKoku();
      if (!k) return;
      openConfirmModal('Hapus Projek Kokurikuler?', `Hapus "${k.name}" beserta seluruh nilainya?`, () => {
        state.cocurricular = state.cocurricular.filter(x => x.id !== k.id);
        activeKokuId = state.cocurricular[0]?.id || null;
        saveState();
        renderCocurricular();
        showToast('Projek kokurikuler dihapus.', 'info');
      });
    }

    function setKokuRating(studentId, aspectId, val) {
      const k = getActiveKoku();
      if (!k) return;
      const st = state.students.find(s => s.id === studentId);
      if (!k.scores[studentId]) k.scores[studentId] = { note: '' };
      k.scores[studentId][aspectId] = val;
      k.scores[studentId].note = buildAutoKokuReflection(st?.nama || 'Siswa', k.name, k.fase || 'C', k.scores[studentId]);
      saveState();
      updateKokuRow(studentId);
      const noteInp = document.getElementById('koku_note_' + studentId);
      if (noteInp) noteInp.value = k.scores[studentId].note;
    }

    function setKokuNote(studentId, note) {
      const k = getActiveKoku();
      if (!k) return;
      if (!k.scores[studentId]) k.scores[studentId] = { note: '' };
      k.scores[studentId].note = note;
      saveState();
    }

    function fillAllKokuAutoReflection() {
      const k = getActiveKoku();
      if (!k) return;
      state.students.forEach(st => {
        if (!k.scores[st.id]) k.scores[st.id] = { note: '' };
        k.scores[st.id].note = buildAutoKokuReflection(st.nama, k.name, k.fase || 'C', k.scores[st.id]);
      });
      saveState();
      renderCocurricular();
      showToast('Catatan refleksi otomatis diperbarui untuk semua siswa.');
    }

    function getStudentKokuSummary(koku, studentId) {
      const rec = koku?.scores?.[studentId] || {};
      let sum = 0, cnt = 0;
      KOKU_DIMENSIONS_8.forEach(d => {
        sum += wordRatingToScore(rec[d.id] || 'Baik');
        cnt++;
      });
      return numberToWordRating(cnt > 0 ? sum / cnt : 80);
    }

    function updateKokuRow(studentId) {
      const k = getActiveKoku();
      if (!k) return;
      const pred = getStudentKokuSummary(k, studentId);
      const el = document.getElementById('koku_pred_' + studentId);
      if (el) el.innerHTML = `<span class="inline-block px-2.5 py-0.5 rounded-full text-[11px] font-semibold border ${getWordRatingBadge(pred)}">${pred}</span>`;
    }

    function renderCocurricularFaseGuide(fase) {
      const cfg = KOKU_PHASE_CONFIG[fase] || KOKU_PHASE_CONFIG.C;
      const guideEl = document.getElementById('kokuFaseGuide');
      if (!guideEl) return;

      guideEl.innerHTML = `
        <div class="p-3.5 rounded-xl bg-edu-50/70 border border-edu-200 space-y-2">
          <div class="flex items-center justify-between">
            <h4 class="font-bold text-edu-900">A. 8 Dimensi Profil Lulusan &amp; Orientasi ${escapeHtml(cfg.title)}</h4>
            <span class="px-2 py-0.5 rounded bg-edu-700 text-white text-[10px] font-bold">Wajib Terintegrasi</span>
          </div>
          <ul class="list-disc pl-4 space-y-0.5 text-slate-700">
            ${cfg.orientations.map(item => `<li>${escapeHtml(item)}</li>`).join('')}
          </ul>
          <div class="pt-1.5 border-t border-edu-200/80 grid grid-cols-1 sm:grid-cols-2 gap-1.5 text-[11px] text-slate-600">
            ${KOKU_DIMENSIONS_8.map(d => `<div><strong class="text-edu-900">${escapeHtml(d.short)}:</strong> ${escapeHtml(d.indicator)}</div>`).join('')}
          </div>
        </div>
        <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200 space-y-2">
          <h4 class="font-bold text-slate-800">B. Alur Proses Kerja &amp; Pemetaan Tahapan (${escapeHtml(cfg.title)})</h4>
          <ol class="list-decimal pl-4 space-y-0.5 text-slate-700">
            ${cfg.workflow.map(step => `<li>${escapeHtml(step)}</li>`).join('')}
          </ol>
          <div class="pt-1.5 border-t border-slate-200 space-y-1 text-[11px]">
            ${cfg.stageMap.map(m => {
              const names = m.dims.map(id => KOKU_DIMENSIONS_8.find(x => x.id === id)?.short).filter(Boolean).join(', ');
              return `<div class="text-slate-700"><span class="font-bold text-edu-800">${escapeHtml(m.stage)}:</span> ${escapeHtml(names)}</div>`;
            }).join('')}
          </div>
        </div>
      `;
    }

    function renderCocurricular() {
      const sel = document.getElementById('selectKoku');
      sel.innerHTML = state.cocurricular.map(k =>
        `<option value="${k.id}" ${k.id === activeKokuId ? 'selected' : ''}>${escapeHtml(k.name)}</option>`
      ).join('');

      const k = getActiveKoku();
      const faseSel = document.getElementById('selectKokuFase');
      const activeFase = k?.fase && ['A', 'B', 'C'].includes(k.fase) ? k.fase : (faseSel?.value || 'C');
      if (faseSel) faseSel.value = activeFase;
      renderCocurricularFaseGuide(activeFase);

      const thead = document.getElementById('kokuHead');
      const tbody = document.getElementById('kokuBody');

      if (!k) {
        thead.innerHTML = '';
        tbody.innerHTML = '<tr><td class="p-8 text-center text-slate-500">Belum ada kegiatan kokurikuler.</td></tr>';
        return;
      }

      const cfg = KOKU_PHASE_CONFIG[activeFase] || KOKU_PHASE_CONFIG.C;
      document.getElementById('printReportTitle').textContent = `Lembar Penilaian Kokurikuler: ${k.name} (${cfg.title})`;
      document.getElementById('printReportMeta').textContent = `Kelas ${state.settings.className} • Semester ${state.settings.semester} • Tahun Ajaran ${state.settings.year}`;

      const groupRow = `
        <tr class="bg-edu-900 text-emerald-50 text-[11px] font-bold">
          <th rowspan="2" class="py-3 px-3 text-center border border-edu-800 w-10">No</th>
          <th rowspan="2" class="py-3 px-4 border border-edu-800 min-w-[190px]">Nama Siswa</th>
          ${cfg.stageMap.map(g => `<th colspan="${g.dims.length}" class="py-2 px-2 text-center border border-edu-700">${escapeHtml(g.stage)}</th>`).join('')}
          <th rowspan="2" class="py-3 px-3 text-center border border-edu-800 bg-edu-800 min-w-[130px]">Predikat Akhir</th>
          <th rowspan="2" class="py-3 px-3 text-center border border-edu-800 bg-edu-800 min-w-[260px]">Catatan Proses &amp; Refleksi (Otomatis)</th>
        </tr>
      `;

      const dimRow = `
        <tr class="bg-edu-700 text-white text-xs font-bold">
          ${cfg.stageMap.map(g => g.dims.map(dimId => {
            const d = KOKU_DIMENSIONS_8.find(x => x.id === dimId);
            return `<th title="${escapeHtml(d.indicator)}" class="py-2.5 px-2 text-center border border-edu-800 min-w-[135px]">${escapeHtml(d.short)}</th>`;
          }).join('')).join('')}
        </tr>
      `;
      thead.innerHTML = groupRow + dimRow;

      const orderedDimIds = cfg.stageMap.flatMap(g => g.dims);

      tbody.innerHTML = state.students.map((st, idx) => {
        if (!k.scores[st.id]) k.scores[st.id] = { note: '' };
        const rec = k.scores[st.id];
        if (!rec.note) {
          rec.note = buildAutoKokuReflection(st.nama, k.name, activeFase, rec);
        }
        const pred = getStudentKokuSummary(k, st.id);

        const cells = orderedDimIds.map(dimId => {
          const val = rec[dimId] || 'Baik';
          return `
            <td class="py-1.5 px-1.5 text-center border border-slate-200">
              <select onchange="setKokuRating('${st.id}', '${dimId}', this.value)"
                class="print-clean-input px-2 py-1 rounded-lg border border-slate-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-edu-600">
                ${WORD_RATINGS.map(w => `<option value="${w}" ${val === w ? 'selected' : ''}>${w}</option>`).join('')}
              </select>
            </td>
          `;
        }).join('');

        return `
          <tr class="hover:bg-slate-50/70 transition">
            <td class="py-2.5 px-3 text-center text-slate-500 border border-slate-200">${idx + 1}</td>
            <td class="py-2.5 px-4 font-semibold text-slate-800 border border-slate-200 whitespace-nowrap">${escapeHtml(st.nama)}</td>
            ${cells}
            <td id="koku_pred_${st.id}" class="py-2.5 px-3 text-center border border-slate-200">
              <span class="inline-block px-2.5 py-0.5 rounded-full text-[11px] font-semibold border ${getWordRatingBadge(pred)}">${pred}</span>
            </td>
            <td class="py-1.5 px-2 border border-slate-200">
              <input id="koku_note_${st.id}" type="text" value="${escapeHtml(rec.note || '')}"
                oninput="setKokuNote('${st.id}', this.value)"
                placeholder="Catatan fase &amp; refleksi..."
                class="print-clean-input w-full px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs focus:outline-none focus:ring-2 focus:ring-edu-600" />
            </td>
          </tr>
        `;
      }).join('');
      saveState();
    }

    function exportCocurricularCSV() {
      const k = getActiveKoku();
      if (!k) return;
      const fase = k.fase || 'C';
      const headers = ['No', 'NIS', 'Nama Siswa', 'Fase', ...KOKU_DIMENSIONS_8.map(d => `"${d.short}"`), 'Predikat Akhir', 'Catatan Refleksi'];
      const rows = state.students.map((st, idx) => {
        const rec = k.scores?.[st.id] || {};
        const vals = KOKU_DIMENSIONS_8.map(d => `"${rec[d.id] || 'Baik'}"`);
        const pred = getStudentKokuSummary(k, st.id);
        return [
          idx + 1,
          `"${st.nis}"`,
          `"${st.nama.replace(/"/g, '""')}"`,
          `"Fase ${fase}"`,
          ...vals,
          `"${pred}"`,
          `"${String(rec.note || '').replace(/"/g, '""')}"`
        ].join(',');
      });
      downloadFile('\uFEFF' + [headers.join(','), ...rows].join('\n'), `kokurikuler-fase-${fase.toLowerCase()}.csv`, 'text/csv;charset=utf-8;');
      showToast(`CSV Kokurikuler (Fase ${fase}) diunduh.`);
    }

    // 5. REKAP LEGER
    function renderLeger() {
      document.getElementById('printReportTitle').textContent = 'Rekap Nilai Akhir (Leger Kelas)';
      document.getElementById('printReportMeta').textContent = `Kelas ${state.settings.className} • Semester ${state.settings.semester} • Tahun Ajaran ${state.settings.year}`;

      const thead = document.getElementById('legerHead');
      const tbody = document.getElementById('legerBody');

      let hRow = `
        <tr class="bg-edu-700 text-white text-xs uppercase font-bold">
          <th class="py-3 px-3 text-center w-10">No</th>
          <th class="py-3 px-4 min-w-[200px]">Nama Siswa</th>
      `;
      state.subjects.forEach(m => { hRow += `<th class="py-3 px-2.5 text-center">${escapeHtml(m.kode)}</th>`; });
      hRow += `
          <th class="py-3 px-3 text-center bg-edu-800">Rata-rata</th>
          <th class="py-3 px-3 text-center bg-edu-800">Peringkat</th>
        </tr>
      `;
      thead.innerHTML = hRow;

      const rows = state.students.map(st => {
        let sum = 0, cnt = 0;
        const mapelAvgs = state.subjects.map(m => {
          const avg = getStudentSubjectAvg(st.id, m);
          if (avg !== null) { sum += avg; cnt++; }
          return avg;
        });
        return { st, mapelAvgs, finalAvg: cnt > 0 ? sum / cnt : null };
      });

      const sortedForRank = [...rows].filter(r => r.finalAvg !== null).sort((a, b) => b.finalAvg - a.finalAvg);
      const rankMap = {};
      sortedForRank.forEach((r, idx) => { rankMap[r.st.id] = idx + 1; });

      tbody.innerHTML = rows.map((r, idx) => {
        let cols = `
          <td class="py-3 px-3 text-center text-slate-500">${idx + 1}</td>
          <td class="py-3 px-4 font-semibold text-slate-800">${escapeHtml(r.st.nama)}</td>
        `;
        r.mapelAvgs.forEach(avg => { cols += `<td class="py-3 px-2.5 text-center">${avg !== null ? avg.toFixed(1) : '-'}</td>`; });
        cols += `
          <td class="py-3 px-3 text-center font-bold text-edu-800 bg-edu-50/50">${r.finalAvg !== null ? r.finalAvg.toFixed(1) : '-'}</td>
          <td class="py-3 px-3 text-center font-bold">${rankMap[r.st.id] ? '#' + rankMap[r.st.id] : '-'}</td>
        `;
        return `<tr class="hover:bg-slate-50 transition">${cols}</tr>`;
      }).join('');
    }

    // 5B. LAPORAN PENDIDIKAN TERINTEGRASI
    function renderLaporanPendidikan() {
      const sel = document.getElementById('selectLaporanStudent');
      const prev = sel.value;
      sel.innerHTML = state.students.map(s => `<option value="${s.id}" ${s.id === prev ? 'selected' : ''}>${escapeHtml(s.nama)} (${escapeHtml(s.nis)})</option>`).join('');
      const st = state.students.find(s => s.id === sel.value) || state.students[0];
      const container = document.getElementById('laporanPendidikanContent');

      if (!st) {
        container.innerHTML = '<div class="bg-white rounded-2xl p-6 border border-slate-200 text-sm text-slate-500">Belum ada data siswa.</div>';
        return;
      }

      document.getElementById('printReportTitle').textContent = `Laporan Pendidikan Terintegrasi — ${st.nama}`;
      document.getElementById('printReportMeta').textContent = `NIS/NISN: ${st.nis} • Kelas ${state.settings.className} • Semester ${state.settings.semester} • TA ${state.settings.year}`;

      // Absensi Harian
      const dates = state.dailyAttendance.dates || [];
      let h = 0, iCnt = 0, sCnt = 0, aCnt = 0;
      dates.forEach(dt => {
        const v = state.dailyAttendance.records?.[dt]?.[st.id] || 'H';
        if (v === 'H') h++; else if (v === 'I') iCnt++; else if (v === 'S') sCnt++; else if (v === 'A') aCnt++;
      });
      const pctHadir = dates.length > 0 ? ((h / dates.length) * 100).toFixed(0) + '%' : '-';

      // Nilai Mapel & Ranking
      const allRanks = state.students
        .map(x => {
          let sum = 0, cnt = 0;
          state.subjects.forEach(m => { const a = getStudentSubjectAvg(x.id, m); if (a !== null) { sum += a; cnt++; } });
          return { id: x.id, avg: cnt > 0 ? sum / cnt : null };
        })
        .filter(x => x.avg !== null)
        .sort((a, b) => b.avg - a.avg);
      const rankIdx = allRanks.findIndex(x => x.id === st.id);
      const rankText = rankIdx !== -1 ? `#${rankIdx + 1}` : '-';

      let mapelSum = 0, mapelCnt = 0;
      const mapelRows = state.subjects.map(m => {
        const tpAvg = getStudentSubjectTpAvg(st.id, m);
        const uts = getExamScore(m.id, st.id, 'uts');
        const uas = getExamScore(m.id, st.id, 'uas');
        const avg = getStudentSubjectAvg(st.id, m);
        if (avg !== null) { mapelSum += avg; mapelCnt++; }
        return `
          <tr>
            <td class="py-2 px-3 font-semibold">${escapeHtml(m.kode)}</td>
            <td class="py-2 px-3">${escapeHtml(m.nama)}</td>
            <td class="py-2 px-3 text-center">${tpAvg !== null ? tpAvg.toFixed(1) : '-'}</td>
            <td class="py-2 px-3 text-center">${uts !== null ? uts : '-'}</td>
            <td class="py-2 px-3 text-center">${uas !== null ? uas : '-'}</td>
            <td class="py-2 px-3 text-center font-bold text-edu-800">${avg !== null ? avg.toFixed(1) : '-'}</td>
          </tr>
        `;
      }).join('');
      const finalAvg = mapelCnt > 0 ? (mapelSum / mapelCnt).toFixed(1) : '-';

      // Ekskul
      const ekskulRows = state.extracurriculars.map(ek => {
        let eh = 0, ei = 0, es = 0, ea = 0;
        ek.dates.forEach(dt => {
          const v = state.attendance?.[ek.id]?.[dt]?.[st.id] || 'H';
          if (v === 'H') eh++; else if (v === 'I') ei++; else if (v === 'S') es++; else if (v === 'A') ea++;
        });
        const epct = ek.dates.length > 0 ? ((eh / ek.dates.length) * 100).toFixed(0) + '%' : '-';
        return `<tr><td class="py-2 px-3 font-semibold">${escapeHtml(ek.name)}</td><td class="py-2 px-3 text-center">${eh}</td><td class="py-2 px-3 text-center">${ei}</td><td class="py-2 px-3 text-center">${es}</td><td class="py-2 px-3 text-center">${ea}</td><td class="py-2 px-3 text-center font-bold">${epct}</td></tr>`;
      }).join('');

      // 7 Kebiasaan
      const habPred = getStudentHabitSummary(st.id);
      const habRec = state.habits?.[st.id] || {};

      // Sikap 8 Profil Lulusan
      const attRec = state.attitudes?.[st.id] || { aspects: {}, note: '' };
      const attDesc = buildAutoAttitudeDescription(st.nama, attRec.aspects || {});

      // Kokurikuler
      const kokuRows = state.cocurricular.map(k => {
        const pred = getStudentKokuSummary(k, st.id);
        const note = k.scores?.[st.id]?.note || buildAutoKokuReflection(st.nama, k.name, k.fase || 'C', k.scores?.[st.id] || {});
        return `<tr><td class="py-2 px-3 font-semibold">${escapeHtml(k.name)} (Fase ${escapeHtml(k.fase || 'C')})</td><td class="py-2 px-3 text-center font-bold">${pred}</td><td class="py-2 px-3 text-xs">${escapeHtml(note)}</td></tr>`;
      }).join('');

      container.innerHTML = `
        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm grid grid-cols-2 sm:grid-cols-4 gap-4 text-xs">
          <div><p class="text-slate-500">Nama Siswa</p><p class="text-sm font-bold text-slate-800">${escapeHtml(st.nama)}</p></div>
          <div><p class="text-slate-500">NIS / NISN</p><p class="text-sm font-mono font-bold text-slate-800">${escapeHtml(st.nis)}</p></div>
          <div><p class="text-slate-500">Rata-rata Akhir</p><p class="text-sm font-extrabold text-edu-800">${finalAvg}</p></div>
          <div><p class="text-slate-500">Peringkat Kelas</p><p class="text-sm font-extrabold text-slate-800">${rankText}</p></div>
        </div>

        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-2">
          <h4 class="text-sm font-bold text-slate-800">1. Nilai Akademik Mata Pelajaran</h4>
          <div class="overflow-x-auto"><table class="w-full text-xs border-collapse border border-slate-200">
            <thead><tr class="bg-edu-50 text-edu-900"><th class="py-2 px-3 text-left">Kode</th><th class="py-2 px-3 text-left">Mata Pelajaran</th><th class="py-2 px-3 text-center">Rata TP</th><th class="py-2 px-3 text-center">UTS</th><th class="py-2 px-3 text-center">UAS</th><th class="py-2 px-3 text-center">Nilai Akhir</th></tr></thead>
            <tbody class="divide-y divide-slate-200">${mapelRows}</tbody>
          </table></div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">
          <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-2">
            <h4 class="text-sm font-bold text-slate-800">2. Rekap Absensi Harian</h4>
            <p class="text-xs text-slate-600">Hadir: <strong>${h}</strong> • Izin: <strong>${iCnt}</strong> • Sakit: <strong>${sCnt}</strong> • Alpha: <strong>${aCnt}</strong> • Persentase: <strong>${pctHadir}</strong></p>
          </div>
          <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-2">
            <h4 class="text-sm font-bold text-slate-800">3. 7 Kebiasaan Anak Indonesia Hebat</h4>
            <p class="text-xs text-slate-700">Predikat: <strong class="text-edu-800">${habPred}</strong></p>
            <p class="text-[11px] text-slate-600">${HABITS_LIST.map(hb => `${hb.label}: ${habRec[hb.id] || 'Baik'}`).join(' • ')}</p>
          </div>
        </div>

        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-2">
          <h4 class="text-sm font-bold text-slate-800">4. Penilaian Sikap (8 Dimensi Profil Lulusan)</h4>
          <p class="text-xs text-slate-700">${escapeHtml(attDesc)}</p>
          <div class="flex flex-wrap gap-2 pt-1">
            ${ATTITUDES_LIST.map(a => `<span class="px-2.5 py-1 rounded-lg bg-slate-100 text-xs font-semibold">${escapeHtml(a.label)}: <strong>${escapeHtml(attRec.aspects?.[a.id] || 'BSH')}</strong></span>`).join('')}
          </div>
        </div>

        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-2">
          <h4 class="text-sm font-bold text-slate-800">5. Kokurikuler</h4>
          <div class="overflow-x-auto"><table class="w-full text-xs border-collapse border border-slate-200">
            <thead><tr class="bg-edu-50 text-edu-900"><th class="py-2 px-3 text-left">Projek</th><th class="py-2 px-3 text-center">Predikat</th><th class="py-2 px-3 text-left">Catatan Refleksi</th></tr></thead>
            <tbody class="divide-y divide-slate-200">${kokuRows || '<tr><td colspan="3" class="py-3 text-center text-slate-400">Belum ada projek.</td></tr>'}</tbody>
          </table></div>
        </div>

        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-2">
          <h4 class="text-sm font-bold text-slate-800">6. Ekstrakurikuler</h4>
          <div class="overflow-x-auto"><table class="w-full text-xs border-collapse border border-slate-200">
            <thead><tr class="bg-edu-50 text-edu-900"><th class="py-2 px-3 text-left">Kegiatan</th><th class="py-2 px-3 text-center">H</th><th class="py-2 px-3 text-center">I</th><th class="py-2 px-3 text-center">S</th><th class="py-2 px-3 text-center">A</th><th class="py-2 px-3 text-center">% Hadir</th></tr></thead>
            <tbody class="divide-y divide-slate-200">${ekskulRows || '<tr><td colspan="6" class="py-3 text-center text-slate-400">Belum ada ekskul.</td></tr>'}</tbody>
          </table></div>
        </div>
      `;
    }

    function exportLaporanCSV() {
      const headers = ['No', 'NIS', 'Nama Siswa', 'Rata-rata Akhir', 'Predikat Kebiasaan', 'Deskripsi Sikap Otomatis'];
      const rows = state.students.map((st, idx) => {
        let sum = 0, cnt = 0;
        state.subjects.forEach(m => { const a = getStudentSubjectAvg(st.id, m); if (a !== null) { sum += a; cnt++; } });
        const avg = cnt > 0 ? (sum / cnt).toFixed(1) : '-';
        const habPred = getStudentHabitSummary(st.id);
        const attDesc = getStudentAttitudeDescription(st.id);
        return [idx + 1, `"${st.nis}"`, `"${st.nama.replace(/"/g, '""')}"`, avg, `"${habPred}"`, `"${attDesc.replace(/"/g, '""')}"`].join(',');
      });
      downloadFile('\uFEFF' + [headers.join(','), ...rows].join('\n'), 'laporan-pendidikan-terintegrasi.csv', 'text/csv;charset=utf-8;');
      showToast('CSV Laporan Pendidikan diunduh.');
    }

    // 6. EXPORT / BACKUP / RESTORE / RESET
    function exportPenilaianCSV() {
      const subject = getActiveSubject();
      if (!subject) return;
      const headers = ['No', 'Nama Siswa'];
      subject.babs.forEach(b => {
        b.tps.forEach(tp => { headers.push(`"${b.nama} - ${tp.label}"`); });
        headers.push(`"KKTP ${b.nama}"`, `"Ketercapaian ${b.nama}"`);
      });
      headers.push('UTS', 'UAS', 'Rata-rata');

      const rows = state.students.map((st, idx) => {
        const vals = [];
        subject.babs.forEach(b => {
          b.tps.forEach(tp => {
            const v = getScore(st.id, tp.id);
            vals.push(v !== null ? v : '');
          });
          const babAvg = getBabAvg(st.id, b);
          const kktp = b.kktp ?? 75;
          vals.push(kktp);
          vals.push(babAvg !== null ? (babAvg >= kktp ? 'T' : 'TR') : '');
        });
        const uts = getExamScore(subject.id, st.id, 'uts');
        const uas = getExamScore(subject.id, st.id, 'uas');
        const avg = getStudentSubjectAvg(st.id, subject);
        return [idx + 1, `"${st.nama.replace(/"/g, '""')}"`, ...vals, uts ?? '', uas ?? '', avg !== null ? avg.toFixed(1) : ''].join(',');
      });

      downloadFile('\uFEFF' + [headers.join(','), ...rows].join('\n'), `nilai-${subject.kode.toLowerCase()}.csv`, 'text/csv;charset=utf-8;');
      showToast(`CSV nilai ${subject.kode} diunduh.`);
    }

    function exportLegerCSV() {
      const headers = ['No', 'Nama Siswa', ...state.subjects.map(m => `"${m.kode}"`), 'Rata-rata Akhir'];
      const rows = state.students.map((st, idx) => {
        let sum = 0, cnt = 0;
        const vals = state.subjects.map(m => {
          const avg = getStudentSubjectAvg(st.id, m);
          if (avg !== null) { sum += avg; cnt++; return avg.toFixed(1); }
          return '';
        });
        return [idx + 1, `"${st.nama.replace(/"/g, '""')}"`, ...vals, cnt > 0 ? (sum / cnt).toFixed(1) : ''].join(',');
      });
      downloadFile('\uFEFF' + [headers.join(','), ...rows].join('\n'), 'leger-nilai-kelas5-sdn8-watopute.csv', 'text/csv;charset=utf-8;');
      showToast('File CSV Leger berhasil diunduh.');
    }

    function backupJSON() {
      downloadFile(JSON.stringify(state, null, 2), 'backup-penilaian-sdn8-watopute.json', 'application/json');
      showToast('File Backup JSON berhasil diunduh.');
    }

    function restoreJSON(e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = ev => {
        try {
          const parsed = JSON.parse(ev.target.result);
          if (!parsed.students || !parsed.subjects) throw new Error('Invalid');
          state = normalizeState(parsed);
          activeMapelId = state.subjects[0]?.id || null;
          activeEkskulId = state.extracurriculars[0]?.id || null;
          activeKokuId = state.cocurricular[0]?.id || null;
          saveState();
          renderCurrentView();
          showToast('Data berhasil dipulihkan dari Backup JSON.');
        } catch (err) {
          showToast('File JSON tidak valid.', 'error');
        } finally {
          e.target.value = '';
        }
      };
      reader.readAsText(file);
    }

    function confirmResetApp() {
      openConfirmModal('Reset Aplikasi?', 'Semua data saat ini akan dikembalikan ke contoh awal.', () => {
        state = getDefaultState();
        activeMapelId = state.subjects[0]?.id || null;
        activeEkskulId = state.extracurriculars[0]?.id || null;
        activeKokuId = state.cocurricular[0]?.id || null;
        saveState();
        renderCurrentView();
        showToast('Aplikasi direset ke data awal.', 'info');
      });
    }

    // 7. PENGATURAN SEKOLAH
    function fillSettingsForm() {
      const s = state.settings;
      document.getElementById('setSchool').value = s.schoolName;
      document.getElementById('setClass').value = s.className;
      document.getElementById('setSemester').value = s.semester;
      document.getElementById('setYear').value = s.year;
      document.getElementById('setTeacher').value = s.teacherName;
      document.getElementById('setTeacherNip').value = s.teacherNip;
      document.getElementById('setPrincipal').value = s.principalName;
      document.getElementById('setPrincipalNip').value = s.principalNip;
    }

    function saveSettings(e) {
      e.preventDefault();
      state.settings = {
        schoolName: document.getElementById('setSchool').value.trim(),
        className: document.getElementById('setClass').value.trim(),
        semester: document.getElementById('setSemester').value.trim(),
        year: document.getElementById('setYear').value.trim(),
        teacherName: document.getElementById('setTeacher').value.trim(),
        teacherNip: document.getElementById('setTeacherNip').value.trim(),
        principalName: document.getElementById('setPrincipal').value.trim(),
        principalNip: document.getElementById('setPrincipalNip').value.trim()
      };
      saveState();
      syncHeaderSchoolInfo();
      showToast('Pengaturan sekolah disimpan.');
    }

    let sikapKihPrintTargetId = null; // null = all students, string = single student

    function buildSikapKihSheetHtml(st, idx) {
      const rec = state.attitudes?.[st.id] || { aspects: {}, note: '' };
      const aspects = rec.aspects || {};
      const desc = buildAutoAttitudeDescription(st.nama, aspects);
      const habRec = state.habits?.[st.id] || {};
      const habPred = getStudentHabitSummary(st.id);
      const journals = state.attitudeJournals.filter(j => j.studentId === st.id).slice(0, 3);

      return `
        <div class="student-print-sheet border border-slate-700 rounded-xl p-4 bg-white">
          <div class="flex justify-between items-start border-b border-slate-400 pb-2 mb-3 text-xs">
            <div>
              <p class="font-bold uppercase text-edu-900">Lembar Penilaian Sikap &amp; 7 Kebiasaan Anak Indonesia Hebat</p>
              <p>No: <strong>${idx + 1}</strong> • Nama Siswa: <strong>${escapeHtml(st.nama)}</strong> • NIS/NISN: <strong>${escapeHtml(st.nis)}</strong> • L/P: <strong>${st.jk}</strong></p>
            </div>
            <div class="text-right">
              <p>Kelas ${escapeHtml(state.settings.className)} • Sem ${escapeHtml(state.settings.semester)}</p>
              <p>TA ${escapeHtml(state.settings.year)}</p>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-3 mb-3">
            <div>
              <p class="text-[11px] font-bold uppercase text-slate-800 mb-1">A. Penilaian Sikap (8 Dimensi Profil Lulusan)</p>
              <table class="w-full text-xs border-collapse">
                <thead>
                  <tr class="bg-emerald-50">
                    <th class="w-8 text-center">No</th>
                    <th>Dimensi Profil Lulusan</th>
                    <th class="w-16 text-center">Predikat</th>
                  </tr>
                </thead>
                <tbody>
                  ${ATTITUDES_LIST.map((a, i) => `
                    <tr>
                      <td class="text-center">${i + 1}</td>
                      <td>${escapeHtml(a.label)}</td>
                      <td class="text-center font-bold">${escapeHtml(aspects[a.id] || 'BSH')}</td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>

            <div>
              <p class="text-[11px] font-bold uppercase text-slate-800 mb-1">B. 7 Kebiasaan Anak Indonesia Hebat</p>
              <table class="w-full text-xs border-collapse">
                <thead>
                  <tr class="bg-emerald-50">
                    <th class="w-8 text-center">No</th>
                    <th>Kebiasaan</th>
                    <th class="w-28 text-center">Capaian</th>
                  </tr>
                </thead>
                <tbody>
                  ${HABITS_LIST.map((h, i) => `
                    <tr>
                      <td class="text-center">${i + 1}</td>
                      <td>${escapeHtml(h.label)}</td>
                      <td class="text-center font-semibold">${escapeHtml(habRec[h.id] || 'Baik')}</td>
                    </tr>
                  `).join('')}
                  <tr>
                    <td colspan="2" class="font-bold text-right">Predikat Keseluruhan</td>
                    <td class="text-center font-bold text-edu-800">${escapeHtml(habPred)}</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>

          <div class="p-2.5 bg-slate-50 border border-slate-300 rounded text-xs mb-2.5">
            <p class="font-bold">Deskripsi Sikap Otomatis:</p>
            <p class="mt-0.5">${escapeHtml(desc)}</p>
          </div>

          ${journals.length ? `
            <div class="text-xs mb-3">
              <p class="font-bold mb-0.5">Catatan Kejadian / Perilaku Terkait:</p>
              <ul class="list-disc pl-5 space-y-0.5">
                ${journals.map(j => `<li>[${escapeHtml(j.date)}] ${escapeHtml(j.note)}</li>`).join('')}
              </ul>
            </div>
          ` : ''}

          <div class="grid grid-cols-2 gap-6 text-center text-[11px] pt-2">
            <div>
              <p>Mengetahui, Kepala Sekolah</p>
              <div class="h-10"></div>
              <p class="font-bold underline">${escapeHtml(state.settings.principalName)}</p>
            </div>
            <div>
              <p>Guru Kelas ${escapeHtml(state.settings.className)}</p>
              <div class="h-10"></div>
              <p class="font-bold underline">${escapeHtml(state.settings.teacherName)}</p>
            </div>
          </div>
        </div>
      `;
    }

    function renderPrintSikapKihPreview() {
      const sel = document.getElementById('selectPrintStudentSikapKih');
      const container = document.getElementById('sikapKihPreviewContainer');
      if (!sel || !container) return;

      const prev = sel.value;
      sel.innerHTML = `<option value="__ALL__">Semua Siswa (1 Lembar/Siswa)</option>` +
        state.students.map(s => `<option value="${s.id}" ${s.id === prev ? 'selected' : ''}>${escapeHtml(s.nama)}</option>`).join('');

      const selectedVal = sel.value || '__ALL__';
      const list = selectedVal === '__ALL__'
        ? state.students
        : state.students.filter(s => s.id === selectedVal);

      container.innerHTML = list.map((st, idx) => buildSikapKihSheetHtml(st, idx)).join('');
    }

    function syncSikapKihPrintContainer(studentId = null) {
      const container = document.getElementById('sikapPrintContainer');
      if (!container) return;
      const list = studentId
        ? state.students.filter(s => s.id === studentId)
        : state.students;
      container.innerHTML = list.map((st, idx) => buildSikapKihSheetHtml(st, idx)).join('');
    }

    function printSingleSikapKih1Sheet() {
      const sel = document.getElementById('selectPrintStudentSikapKih');
      const targetId = (sel && sel.value && sel.value !== '__ALL__') ? sel.value : (state.students[0]?.id || null);
      sikapKihPrintTargetId = targetId;
      document.body.classList.add('print-sikap-kih-1sheet');
      syncHeaderSchoolInfo();
      document.getElementById('printReportTitle').textContent = 'Lembar Penilaian Sikap & 7 Kebiasaan Hebat (1 Lembar)';
      document.getElementById('printReportMeta').textContent = `Kelas ${state.settings.className} • Semester ${state.settings.semester} • Tahun Ajaran ${state.settings.year}`;
      syncSikapKihPrintContainer(targetId);
      window.print();
      setTimeout(() => {
        document.body.classList.remove('print-sikap-kih-1sheet');
        if (currentView === 'sikap') buildSikapPrintSheets(sikapPrintMode === 'single' ? document.getElementById('selectPrintStudentSikap').value : null);
      }, 300);
    }

    function printAllSikapKih1Sheet() {
      sikapKihPrintTargetId = null;
      document.body.classList.add('print-sikap-kih-1sheet');
      syncHeaderSchoolInfo();
      document.getElementById('printReportTitle').textContent = 'Lembar Penilaian Sikap & 7 Kebiasaan Hebat Semua Siswa';
      document.getElementById('printReportMeta').textContent = `Kelas ${state.settings.className} • Semester ${state.settings.semester} • Tahun Ajaran ${state.settings.year}`;
      syncSikapKihPrintContainer(null);
      window.print();
      setTimeout(() => {
        document.body.classList.remove('print-sikap-kih-1sheet');
        if (currentView === 'sikap') buildSikapPrintSheets(sikapPrintMode === 'single' ? document.getElementById('selectPrintStudentSikap').value : null);
      }, 300);
    }

    function buildWordDocumentHtml(title, bodyHtml) {
      return `<!DOCTYPE html>
<html xmlns:o="urn:schemas-microsoft-com:office:office"
      xmlns:w="urn:schemas-microsoft-com:office:word"
      xmlns="http://www.w3.org/TR/REC-html40">
<head>
  <meta charset="utf-8">
  <title>${escapeHtml(title)}</title>
  <style>
    @page {
      size: A4 portrait;
      margin: 2cm 2cm 2cm 2cm;
    }
    body {
      font-family: Calibri, Arial, sans-serif;
      font-size: 10.5pt;
      color: #111827;
      margin: 0;
    }
    h1, h2, h3 { margin: 0 0 6px 0; }
    table { width: 100%; border-collapse: collapse; margin-bottom: 10px; font-size: 9.5pt; }
    th, td { border: 1px solid #334155; padding: 4px 6px; text-align: left; }
    th { background: #e8f5e9; font-weight: bold; }
    .sheet { page-break-after: always; }
    .sheet:last-child { page-break-after: auto; }
    .kop { text-align: center; border-bottom: 2px solid #0f172a; padding-bottom: 8px; margin-bottom: 12px; }
  </style>
</head>
<body>${bodyHtml}</body>
</html>`;
    }

    function exportSikapKihWord() {
      const sel = document.getElementById('selectPrintStudentSikapKih');
      const selectedVal = sel?.value || '__ALL__';
      const list = selectedVal === '__ALL__' ? state.students : state.students.filter(s => s.id === selectedVal);
      const sheets = list.map((st, idx) => `<div class="sheet">${buildSikapKihSheetHtml(st, idx)}</div>`).join('');
      const kop = `<div class="kop"><h2>${escapeHtml(state.settings.schoolName)}</h2><p>Lembar Penilaian Sikap &amp; 7 Kebiasaan Hebat • Kelas ${escapeHtml(state.settings.className)} • TA ${escapeHtml(state.settings.year)}</p></div>`;
      downloadFile('﻿' + buildWordDocumentHtml('Print Sikap & 7 KIH', kop + sheets), 'print-sikap-dan-7-kih-1-lembar.doc', 'application/msword;charset=utf-8;');
      showToast('File Word (.doc) Sikap & 7 KIH berhasil diunduh.');
    }

    function exportAllWord() {
      const kop = `<div class="kop"><h2>${escapeHtml(state.settings.schoolName)}</h2><p>Rekap Penilaian Hasil Belajar Siswa • Kelas ${escapeHtml(state.settings.className)} • Sem ${escapeHtml(state.settings.semester)} • TA ${escapeHtml(state.settings.year)}</p></div>`;
      const siswaRows = state.students.map((s, i) => `<tr><td>${i+1}</td><td>${escapeHtml(s.nis)}</td><td>${escapeHtml(s.nama)}</td><td>${s.jk}</td></tr>`).join('');
      const siswaSec = `<h3>1. Data Siswa</h3><table><thead><tr><th>No</th><th>NIS/NISN</th><th>Nama</th><th>L/P</th></tr></thead><tbody>${siswaRows}</tbody></table>`;

      const legerHeaders = state.subjects.map(m => `<th>${escapeHtml(m.kode)}</th>`).join('');
      const legerRows = state.students.map((st, idx) => {
        let sum = 0, cnt = 0;
        const vals = state.subjects.map(m => {
          const avg = getStudentSubjectAvg(st.id, m);
          if (avg !== null) { sum += avg; cnt++; return `<td>${avg.toFixed(1)}</td>`; }
          return `<td>-</td>`;
        }).join('');
        const fin = cnt > 0 ? (sum / cnt).toFixed(1) : '-';
        return `<tr><td>${idx+1}</td><td>${escapeHtml(st.nama)}</td>${vals}<td><b>${fin}</b></td></tr>`;
      }).join('');
      const legerSec = `<h3>2. Rekap Leger Nilai</h3><table><thead><tr><th>No</th><th>Nama Siswa</th>${legerHeaders}<th>Rata-rata</th></tr></thead><tbody>${legerRows}</tbody></table>`;

      const sikapKihSec = `<h3>3. Penilaian Sikap &amp; 7 Kebiasaan Hebat (1 Lembar per Siswa)</h3>` +
        state.students.map((st, idx) => `<div class="sheet">${buildSikapKihSheetHtml(st, idx)}</div>`).join('');

      downloadFile('﻿' + buildWordDocumentHtml('Semua Penilaian Siswa', kop + siswaSec + legerSec + sikapKihSec), 'semua-penilaian-siswa-sdn8-watopute.doc', 'application/msword;charset=utf-8;');
      showToast('File Word (.doc) Semua Penilaian berhasil diunduh.');
    }

    function printAllPDF() {
      document.body.classList.add('print-sikap-kih-1sheet');
      syncHeaderSchoolInfo();
      document.getElementById('printReportTitle').textContent = 'Cetak Semua Penilaian (Sikap & 7 KIH per Siswa)';
      document.getElementById('printReportMeta').textContent = `Kelas ${state.settings.className} • Semester ${state.settings.semester} • Tahun Ajaran ${state.settings.year}`;
      syncSikapKihPrintContainer(null);
      window.print();
      setTimeout(() => {
        document.body.classList.remove('print-sikap-kih-1sheet');
        if (currentView === 'sikap') buildSikapPrintSheets(sikapPrintMode === 'single' ? document.getElementById('selectPrintStudentSikap').value : null);
      }, 300);
    }

    function printReport() {
      syncHeaderSchoolInfo();
      if (currentView === 'sikap') {
        buildSikapPrintSheets(sikapPrintMode === 'single' ? document.getElementById('selectPrintStudentSikap').value : null);
      }
      if (currentView === 'print_sikap_kih') {
        const sel = document.getElementById('selectPrintStudentSikapKih');
        const targetId = (sel && sel.value && sel.value !== '__ALL__') ? sel.value : null;
        document.body.classList.add('print-sikap-kih-1sheet');
        syncSikapKihPrintContainer(targetId);
      }
      const meta = VIEW_META[currentView];
      if (meta && !['penilaian', 'leger', 'ekskul', 'absensi', 'kebiasaan', 'sikap', 'print_sikap_kih', 'kokurikuler', 'laporan'].includes(currentView)) {
        document.getElementById('printReportTitle').textContent = meta[0];
        document.getElementById('printReportMeta').textContent = `Kelas ${state.settings.className} • Semester ${state.settings.semester} • Tahun Ajaran ${state.settings.year}`;
      }
      window.print();
      setTimeout(() => document.body.classList.remove('print-sikap-kih-1sheet'), 300);
    }

    function downloadFile(content, filename, mimeType) {
      const blob = new Blob([content], { type: mimeType });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
    }

    function escapeHtml(str) {
      return String(str).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;');
    }

    window.onload = function() {
      initAuthLock();
      loadState();
      navigate('dashboard');
    };
  </script>

</body></html>
