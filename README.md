# SS-DYNAMIC-FIX-INVOICE-AND-RECEIPT
SS DYNAMIC FIX INVOICE AND RECEIPT
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SS Dynamic Fix - Enterprise Invoice, Receipt & Quotation Suite</title>
    
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome 6 Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <!-- html2pdf.js Bundle -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        brandRed: '#DC2626',
                        brandRedDark: '#991B1B',
                        brandBlack: '#09090B',
                        brandGray: '#141417',
                        brandCard: '#1F1F23'
                    }
                }
            }
        }
    </script>

    <style>
        /* Tech Circuit & Grid Background */
        body {
            background-color: #09090B;
            background-image: 
                radial-gradient(rgba(220, 38, 38, 0.14) 1px, transparent 0),
                linear-gradient(to bottom, rgba(9, 9, 11, 0.90), rgba(9, 9, 11, 0.98));
            background-size: 32px 32px, 100% 100%;
            background-attachment: fixed;
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: #141417; }
        ::-webkit-scrollbar-thumb { background: #3f3f46; border-radius: 9999px; }
        ::-webkit-scrollbar-thumb:hover { background: #DC2626; }

        /* Exact A4 Canvas Dimensions for Clean PDF Rendering */
        .a4-canvas {
            width: 210mm;
            min-height: 296mm;
            margin: auto;
            background: #ffffff !important;
            color: #111827 !important;
            box-sizing: border-box;
            position: relative;
        }

        @media screen and (max-width: 1024px) {
            .preview-scroll-wrapper {
                overflow-x: auto;
            }
        }

        /* Dedicated Print Media Rules */
        @media print {
            @page {
                size: A4 portrait;
                margin: 0;
            }
            body {
                background: #ffffff !important;
                margin: 0 !important;
                padding: 0 !important;
            }
            .no-print {
                display: none !important;
            }
            main {
                display: block !important;
                margin: 0 !important;
                padding: 0 !important;
                max-width: 100% !important;
            }
            .preview-scroll-wrapper {
                background: none !important;
                border: none !important;
                padding: 0 !important;
                box-shadow: none !important;
                overflow: visible !important;
            }
            .a4-canvas {
                box-shadow: none !important;
                border: none !important;
                width: 210mm !important;
                min-height: 296mm !important;
                margin: 0 !important;
            }
        }
    </style>
</head>
<body class="text-gray-200 font-sans min-h-screen pb-16 antialiased selection:bg-brandRed selection:text-white">

    <!-- Top Command Navbar -->
    <header class="no-print bg-brandGray/95 border-b border-brandRed/40 sticky top-0 z-40 backdrop-blur-md shadow-2xl">
        <div class="max-w-[1440px] mx-auto px-4 py-3 flex flex-col lg:flex-row justify-between items-center gap-3">
            <div class="flex items-center gap-3.5">
                <div class="w-11 h-11 rounded-xl bg-gradient-to-br from-brandRed to-brandRedDark flex items-center justify-center text-xl font-black text-white shadow-lg shadow-brandRed/30 border border-red-400/30">
                    SS
                </div>
                <div>
                    <h1 class="text-lg sm:text-xl font-black tracking-wider text-white flex items-center gap-2">
                        SS DYNAMIC FIX
                        <span class="text-[10px] bg-brandRed/20 text-red-400 border border-brandRed/40 px-2 py-0.5 rounded font-bold uppercase tracking-widest">Pro Billing v2.0</span>
                    </h1>
                    <p class="text-[11px] text-gray-400">SS DYNAMIC TELECOMMUNICATION (MA0200450) &bull; Alor Gajah, Melaka</p>
                </div>
            </div>

            <div class="flex flex-wrap items-center gap-2.5">
                <!-- Live Auto-Save Indicator -->
                <span id="autoSaveStatus" class="text-[11px] text-emerald-400 bg-emerald-950/40 border border-emerald-800/50 px-2.5 py-1.5 rounded-lg flex items-center gap-1.5">
                    <i class="fa-solid fa-cloud-check"></i> Auto-Synced
                </span>

                <!-- Saved Records Ledger Button -->
                <button type="button" onclick="toggleHistoryModal()" class="bg-zinc-800 hover:bg-zinc-700 text-white border border-zinc-700 px-3 py-1.5 rounded-lg text-xs font-bold flex items-center gap-2 transition">
                    <i class="fa-solid fa-folder-open text-brandRed"></i> Records Ledger
                    <span id="historyCountBadge" class="bg-brandRed text-white text-[10px] px-1.5 py-0.2 rounded-full font-mono">0</span>
                </button>

                <!-- Bank & Shop Settings Button -->
                <button type="button" onclick="toggleSettingsModal()" class="bg-zinc-800 hover:bg-zinc-700 text-gray-200 border border-zinc-700 px-3 py-1.5 rounded-lg text-xs font-bold flex items-center gap-1.5 transition" title="Configure Bank Account & Shop Details">
                    <i class="fa-solid fa-gear text-gray-400"></i> Bank Setup
                </button>
            </div>
        </div>
    </header>

    <!-- Main Workspace -->
    <main class="max-w-[1440px] mx-auto px-4 mt-6 grid grid-cols-1 lg:grid-cols-12 gap-6">
        
        <!-- LEFT PANEL: Billing & Repair Control (5 Columns) -->
        <section class="no-print lg:col-span-5 bg-brandGray border border-zinc-800 p-5 rounded-2xl shadow-2xl space-y-5 h-fit">
            
            <div class="flex items-center justify-between border-b border-zinc-800 pb-3">
                <h2 class="text-base font-bold text-white flex items-center gap-2">
                    <i class="fa-solid fa-microchip text-brandRed"></i> Repair & Billing Terminal
                </h2>
                <div class="flex items-center gap-2">
                    <button type="button" onclick="saveCurrentRecord()" class="text-xs bg-emerald-600/20 hover:bg-emerald-600 text-emerald-300 hover:text-white border border-emerald-600/40 px-2.5 py-1 rounded-lg font-bold transition flex items-center gap-1">
                        <i class="fa-solid fa-floppy-disk"></i> Save Record
                    </button>
                    <button type="button" onclick="resetForm()" class="text-xs bg-zinc-800 hover:bg-red-950 text-gray-400 hover:text-red-400 border border-zinc-700 px-2.5 py-1 rounded-lg transition flex items-center gap-1">
                        <i class="fa-solid fa-rotate-right"></i> New
                    </button>
                </div>
            </div>

            <form id="invoiceForm" onsubmit="event.preventDefault();" class="space-y-4">
                
                <!-- Document Type, ID & Date -->
                <div class="grid grid-cols-12 gap-2.5">
                    <div class="col-span-5">
                        <label class="block text-[11px] font-semibold text-gray-400 mb-1">Document Type</label>
                        <select id="docType" onchange="handleDocTypeChange()" class="w-full bg-black/70 border border-zinc-700 text-white rounded-lg px-2.5 py-2 text-xs font-bold focus:border-brandRed focus:outline-none">
                            <option value="INVOICE">INVOICE</option>
                            <option value="OFFICIAL RECEIPT">OFFICIAL RECEIPT</option>
                            <option value="QUOTATION">QUOTATION</option>
                            <option value="JOB SHEET">JOB SHEET</option>
                        </select>
                    </div>
                    <div class="col-span-4">
                        <label class="block text-[11px] font-semibold text-gray-400 mb-1">Reference No.</label>
                        <div class="relative">
                            <input type="text" id="invNo" oninput="updatePreview()" class="w-full bg-black/70 border border-zinc-700 text-red-400 rounded-lg pl-2.5 pr-7 py-2 text-xs font-mono font-bold focus:border-brandRed focus:outline-none">
                            <button type="button" onclick="regenerateID()" class="absolute right-2 top-2 text-gray-400 hover:text-white text-xs" title="Auto-Generate ID">
                                <i class="fa-solid fa-arrows-rotate"></i>
                            </button>
                        </div>
                    </div>
                    <div class="col-span-3">
                        <label class="block text-[11px] font-semibold text-gray-400 mb-1">Issue Date</label>
                        <input type="date" id="docDate" onchange="updatePreview()" class="w-full bg-black/70 border border-zinc-700 text-gray-200 rounded-lg px-2 py-2 text-[11px] focus:border-brandRed focus:outline-none">
                    </div>
                </div>

                <!-- Customer Details -->
                <div class="bg-black/30 border border-zinc-800/80 p-3.5 rounded-xl space-y-2.5">
                    <h3 class="text-[11px] font-bold text-brandRed uppercase tracking-wider flex items-center gap-1.5">
                        <i class="fa-solid fa-user-tag"></i> Customer Information
                    </h3>
                    <input type="text" id="clientName" placeholder="Customer Full Name / Company *" oninput="updatePreview()" class="w-full bg-black/70 border border-zinc-700 text-white rounded-lg px-3 py-2 text-xs focus:border-brandRed focus:outline-none">
                    <div class="grid grid-cols-2 gap-2.5">
                        <input type="tel" id="clientPhone" placeholder="WhatsApp / Phone (e.g. 011...)*" oninput="updatePreview()" class="w-full bg-black/70 border border-zinc-700 text-white rounded-lg px-3 py-2 text-xs font-mono focus:border-brandRed focus:outline-none">
                        <input type="email" id="clientEmail" placeholder="Email / IC / Address (Optional)" oninput="updatePreview()" class="w-full bg-black/70 border border-zinc-700 text-white rounded-lg px-3 py-2 text-xs focus:border-brandRed focus:outline-none">
                    </div>
                </div>

                <!-- Device Specifications -->
                <div class="bg-black/30 border border-zinc-800/80 p-3.5 rounded-xl space-y-2.5">
                    <h3 class="text-[11px] font-bold text-brandRed uppercase tracking-wider flex items-center gap-1.5">
                        <i class="fa-solid fa-laptop-medical"></i> Device Hardware Profile
                    </h3>
                    <div class="grid grid-cols-3 gap-2">
                        <select id="deviceType" onchange="updatePreview()" class="w-full bg-black/70 border border-zinc-700 text-white rounded-lg px-2 py-2 text-xs focus:border-brandRed focus:outline-none">
                            <option value="📱 Smartphone">📱 Phone</option>
                            <option value="💻 Laptop / Mac">💻 Laptop</option>
                            <option value="📟 Tablet / iPad">📟 Tablet</option>
                            <option value="🖥️ Desktop PC">🖥️ Desktop</option>
                            <option value="🎮 Console">🎮 Console</option>
                        </select>
                        <input type="text" id="deviceBrand" placeholder="Brand (Apple, Oppo, Asus)" oninput="updatePreview()" class="col-span-2 bg-black/70 border border-zinc-700 text-white rounded-lg px-3 py-2 text-xs focus:border-brandRed focus:outline-none">
                    </div>
                    <div class="grid grid-cols-2 gap-2">
                        <input type="text" id="deviceModel" placeholder="Model (e.g. iPhone 13 Pro)" oninput="updatePreview()" class="bg-black/70 border border-zinc-700 text-white rounded-lg px-3 py-2 text-xs focus:border-brandRed focus:outline-none">
                        <input type="text" id="codeModel" placeholder="IMEI / Serial / Passcode" oninput="updatePreview()" class="bg-black/70 border border-zinc-700 text-white rounded-lg px-3 py-2 text-xs font-mono focus:border-brandRed focus:outline-none">
                    </div>
                    <input type="text" id="deviceCondition" placeholder="Pre-Repair Condition / Fault Notes (e.g. No Display, Water Damage)" oninput="updatePreview()" class="w-full bg-black/70 border border-zinc-700 text-gray-300 rounded-lg px-3 py-1.5 text-xs focus:border-brandRed focus:outline-none">
                </div>

                <!-- Dynamic Itemized Repair Services + Quick Presets -->
                <div class="bg-black/30 border border-zinc-800/80 p-3.5 rounded-xl space-y-2.5">
                    <div class="flex justify-between items-center">
                        <h3 class="text-[11px] font-bold text-brandRed uppercase tracking-wider flex items-center gap-1.5">
                            <i class="fa-solid fa-screwdriver-wrench"></i> Services & Spare Parts
                        </h3>
                        <button type="button" onclick="addItemRow()" class="text-[11px] bg-brandRed hover:bg-brandRedDark text-white px-2.5 py-1 rounded-md font-bold transition flex items-center gap-1 shadow">
                            <i class="fa-solid fa-plus text-[9px]"></i> Add Line
                        </button>
                    </div>

                    <!-- Quick Add Shop Presets -->
                    <div class="flex flex-wrap gap-1.5 pb-1">
                        <button type="button" onclick="addItemRow('LCD / OLED Display Replacement + Seal', 1, 150)" class="text-[10px] bg-zinc-800 hover:bg-zinc-700 text-gray-300 border border-zinc-700 px-2 py-0.5 rounded transition">+ LCD Screen</button>
                        <button type="button" onclick="addItemRow('Original High-Capacity Battery Replacement', 1, 90)" class="text-[10px] bg-zinc-800 hover:bg-zinc-700 text-gray-300 border border-zinc-700 px-2 py-0.5 rounded transition">+ Battery</button>
                        <button type="button" onclick="addItemRow('Charging Port / Flex Ribbon Replacement', 1, 80)" class="text-[10px] bg-zinc-800 hover:bg-zinc-700 text-gray-300 border border-zinc-700 px-2 py-0.5 rounded transition">+ Charging Port</button>
                        <button type="button" onclick="addItemRow('Motherboard Micro-Soldering / IC Repair', 1, 250)" class="text-[10px] bg-zinc-800 hover:bg-zinc-700 text-gray-300 border border-zinc-700 px-2 py-0.5 rounded transition">+ Motherboard IC</button>
                        <button type="button" onclick="addItemRow('Full Chemical Ultrasonic Water Recovery', 1, 120)" class="text-[10px] bg-zinc-800 hover:bg-zinc-700 text-gray-300 border border-zinc-700 px-2 py-0.5 rounded transition">+ Water Damage</button>
                        <button type="button" onclick="addItemRow('Software Flash / OS Reinstall & Thermal Paste', 1, 60)" class="text-[10px] bg-zinc-800 hover:bg-zinc-700 text-gray-300 border border-zinc-700 px-2 py-0.5 rounded transition">+ Software/Service</button>
                    </div>

                    <div id="itemsContainer" class="space-y-2 max-h-52 overflow-y-auto pr-1">
                        <!-- Dynamic rows injected here -->
                    </div>
                </div>

                <!-- Warranty, Payment Status & Method -->
                <div class="grid grid-cols-3 gap-2.5">
                    <div>
                        <label class="block text-[11px] font-semibold text-gray-400 mb-1">Warranty Tier</label>
                        <select id="warranty" onchange="updatePreview()" class="w-full bg-black/70 border border-zinc-700 text-white rounded-lg px-2 py-2 text-xs focus:border-brandRed focus:outline-none">
                            <option value="NO WARRANTY">No Warranty</option>
                            <option value="7 Days Warranty">7 Days</option>
                            <option value="14 Days Warranty">14 Days</option>
                            <option value="30 Days Warranty" selected>30 Days</option>
                            <option value="60 Days Warranty">60 Days</option>
                            <option value="90 Days Warranty">90 Days</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-[11px] font-semibold text-gray-400 mb-1">Payment Status</label>
                        <select id="paymentStatus" onchange="handlePaymentStatusChange()" class="w-full bg-black/70 border border-zinc-700 text-white rounded-lg px-2 py-2 text-xs font-bold focus:border-brandRed focus:outline-none">
                            <option value="UNPAID">UNPAID</option>
                            <option value="PARTIAL">DEPOSIT PAID</option>
                            <option value="PAID">PAID IN FULL</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-[11px] font-semibold text-gray-400 mb-1">Payment Method</label>
                        <select id="paymentMethod" onchange="updatePreview()" class="w-full bg-black/70 border border-zinc-700 text-gray-200 rounded-lg px-2 py-2 text-xs focus:border-brandRed focus:outline-none">
                            <option value="Cash / Tunai">Cash / Tunai</option>
                            <option value="DuitNow QR">DuitNow QR</option>
                            <option value="Online Transfer">Online Transfer</option>
                            <option value="Debit / Credit Card">Card Terminal</option>
                            <option value="Pending">Pending</option>
                        </select>
                    </div>
                </div>

                <!-- Financial Adjustments -->
                <div class="bg-black/40 border border-zinc-800 p-3 rounded-xl grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-[11px] text-gray-400 mb-1">Amount Paid / Deposit (RM)</label>
                        <input type="number" id="depositAmount" value="0.00" min="0" step="0.01" oninput="updatePreview()" class="w-full bg-black/70 border border-zinc-700 text-emerald-400 font-mono font-bold rounded-lg px-3 py-1.5 text-xs focus:border-brandRed focus:outline-none">
                    </div>
                    <div>
                        <label class="block text-[11px] text-gray-400 mb-1">Discount Given (RM)</label>
                        <input type="number" id="discountAmount" value="0.00" min="0" step="0.01" oninput="updatePreview()" class="w-full bg-black/70 border border-zinc-700 text-amber-400 font-mono font-bold rounded-lg px-3 py-1.5 text-xs focus:border-brandRed focus:outline-none">
                    </div>
                </div>

                <!-- Customer Digital Signature Pad -->
                <div class="bg-black/30 border border-zinc-800/80 p-3 rounded-xl">
                    <div class="flex justify-between items-center mb-1.5">
                        <span class="text-[11px] font-bold text-gray-400 uppercase tracking-wider flex items-center gap-1.5">
                            <i class="fa-solid fa-signature text-brandRed"></i> Customer / Technician Sign-Off
                        </span>
                        <button type="button" onclick="clearSignature()" class="text-[10px] text-gray-400 hover:text-red-400 underline">Clear Signature</button>
                    </div>
                    <canvas id="signaturePad" width="420" height="75" class="w-full h-[75px] bg-zinc-950 border border-dashed border-zinc-700 rounded-lg cursor-crosshair touch-none"></canvas>
                </div>

            </form>
        </section>

        <!-- RIGHT PANEL: Live A4 Print Canvas & Multi-Format Export (7 Columns) -->
        <section class="lg:col-span-7 flex flex-col space-y-4">
            
            <!-- Multi-Format Export Action Toolbar -->
            <div class="no-print bg-brandGray p-3.5 rounded-2xl border border-zinc-800 flex flex-wrap gap-2 items-center justify-between shadow-xl">
                <span class="text-xs font-bold text-gray-300 flex items-center gap-2">
                    <span class="w-2.5 h-2.5 rounded-full bg-emerald-500 animate-pulse"></span>
                    Live A4 Document Preview
                </span>
                
                <div class="flex flex-wrap gap-2">
                    <!-- WhatsApp Direct Dispatch -->
                    <button type="button" onclick="handleWhatsAppDispatch()" class="bg-emerald-600 hover:bg-emerald-500 text-white px-3 py-2 rounded-xl text-xs font-bold flex items-center gap-1.5 transition shadow-lg shadow-emerald-900/30">
                        <i class="fa-brands fa-whatsapp text-sm"></i> WhatsApp PDF
                    </button>
                    <!-- PDF Download -->
                    <button type="button" onclick="downloadPDF()" class="bg-brandRed hover:bg-brandRedDark text-white px-3 py-2 rounded-xl text-xs font-bold flex items-center gap-1.5 transition shadow-lg shadow-brandRed/30">
                        <i class="fa-solid fa-file-pdf text-sm"></i> PDF
                    </button>
                    <!-- Word Export -->
                    <button type="button" onclick="exportToWord()" class="bg-blue-600 hover:bg-blue-500 text-white px-3 py-2 rounded-xl text-xs font-bold flex items-center gap-1.5 transition">
                        <i class="fa-solid fa-file-word text-sm"></i> Word
                    </button>
                    <!-- Excel/CSV Ledger Export -->
                    <button type="button" onclick="exportToExcelCSV()" class="bg-teal-700 hover:bg-teal-600 text-white px-3 py-2 rounded-xl text-xs font-bold flex items-center gap-1.5 transition">
                        <i class="fa-solid fa-file-excel text-sm"></i> Excel
                    </button>
                    <!-- Native Print -->
                    <button type="button" onclick="window.print()" class="bg-zinc-800 hover:bg-zinc-700 text-gray-200 px-3 py-2 rounded-xl text-xs font-bold flex items-center gap-1.5 transition">
                        <i class="fa-solid fa-print"></i> Print
                    </button>
                </div>
            </div>

            <!-- A4 Canvas Container -->
            <div class="preview-scroll-wrapper bg-zinc-950 p-3 sm:p-5 rounded-2xl border border-zinc-800 shadow-2xl flex justify-center">
                
                <!-- PRINTABLE A4 DOCUMENT -->
                <div id="invoiceCanvas" class="a4-canvas p-9 flex flex-col justify-between text-xs font-sans shadow-2xl">
                    
                    <!-- Top Header & Body -->
                    <div>
                        <!-- Company Header -->
                        <div class="flex justify-between items-start border-b-2 border-zinc-900 pb-5 mb-5">
                            <div>
                                <div class="flex items-center gap-3 mb-2">
                                    <div class="w-11 h-11 bg-red-600 text-white font-black text-xl flex items-center justify-center rounded-lg">
                                        SS
                                    </div>
                                    <div>
                                        <h1 class="text-xl font-black tracking-tight text-gray-900 leading-none">SS DYNAMIC FIX</h1>
                                        <span class="text-[9px] text-red-600 font-bold uppercase tracking-widest">Smartphones &amp; Laptops Hardware Specialist</span>
                                    </div>
                                </div>
                                <p class="text-[10px] text-gray-600 leading-relaxed max-w-xs">
                                    <strong>SS DYNAMIC TELECOMMUNICATION</strong> (SSM: MA0200450)<br>
                                    No 2, Bangunan Terminal Bas, Kompleks AG Sentral,<br>
                                    78000 Alor Gajah, Melaka, Malaysia.<br>
                                    <span class="font-bold text-gray-800">Hotline / WhatsApp:</span> +6011-5145 3147
                                </p>
                            </div>
                            <div class="text-right">
                                <h2 id="prevDocType" class="text-2xl font-black text-gray-900 tracking-wider uppercase">INVOICE</h2>
                                <p class="text-xs text-red-600 font-mono font-bold mt-1" id="prevInvNo">#INV-000000</p>
                                <p class="text-[11px] text-gray-600 mt-0.5" id="prevDate">Date: --/--/----</p>
                                <p class="text-[10px] text-gray-500 mt-0.5">Method: <span id="prevPayMethod" class="font-semibold text-gray-800">Cash / Tunai</span></p>
                            </div>
                        </div>

                        <!-- Customer & Payment Status Banner -->
                        <div class="grid grid-cols-2 gap-4 mb-5 bg-gray-50 p-3.5 rounded-lg border border-gray-200">
                            <div>
                                <span class="text-[9px] uppercase font-bold text-gray-400 tracking-wider block mb-0.5">Billed To / Customer</span>
                                <h3 id="prevClientName" class="font-bold text-gray-900 text-sm">Customer Name</h3>
                                <p id="prevClientPhone" class="text-xs text-gray-700 font-mono">+601XXXXXXXX</p>
                                <p id="prevClientEmail" class="text-[11px] text-gray-500"></p>
                            </div>
                            <div class="text-right flex flex-col justify-between items-end">
                                <span class="text-[9px] uppercase font-bold text-gray-400 tracking-wider block">Payment Status</span>
                                <div id="prevBadge" class="inline-block px-3.5 py-1 rounded-full text-[10px] font-black bg-red-100 text-red-700 border border-red-300">
                                    UNPAID
                                </div>
                                <span class="text-[10px] text-gray-500">Warranty: <strong id="prevWarrantyTop" class="text-gray-800">30 Days Warranty</strong></span>
                            </div>
                        </div>

                        <!-- Fixed Single-Instance Device Diagnostic Overview -->
                        <div class="mb-5 border border-gray-300 rounded-lg overflow-hidden">
                            <div class="bg-zinc-900 text-white px-3 py-1.5 text-[10px] font-bold uppercase tracking-wider flex justify-between items-center">
                                <span>Device Diagnostic &amp; Hardware Specifications</span>
                                <span id="prevDeviceType" class="text-red-400">📱 Smartphone</span>
                            </div>
                            <div class="grid grid-cols-3 gap-3 p-3 bg-gray-50 text-xs">
                                <div>
                                    <span class="text-gray-400 block text-[9px] uppercase font-bold">Manufacturer / Brand</span>
                                    <span id="prevBrand" class="font-bold text-gray-900">-</span>
                                </div>
                                <div>
                                    <span class="text-gray-400 block text-[9px] uppercase font-bold">Model Variant</span>
                                    <span id="prevModel" class="font-bold text-gray-900">-</span>
                                </div>
                                <div>
                                    <span class="text-gray-400 block text-[9px] uppercase font-bold">IMEI / Serial / Passcode</span>
                                    <span id="prevCodeModel" class="font-mono font-semibold text-gray-800">-</span>
                                </div>
                            </div>
                            <div id="prevConditionRow" class="hidden border-t border-gray-200 px-3 py-1.5 bg-white text-[10px] text-gray-600">
                                <span class="font-bold text-gray-800 uppercase">Diagnostic / Fault Remarks:</span> <span id="prevConditionText"></span>
                            </div>
                        </div>

                        <!-- Itemized Services Table -->
                        <table class="w-full mb-5 border-collapse">
                            <thead>
                                <tr class="bg-gray-100 border-y-2 border-gray-300 text-left text-[10px] font-bold text-gray-700 uppercase tracking-wider">
                                    <th class="py-2 px-2 w-8">#</th>
                                    <th class="py-2 px-2">Repair Service / Replacement Component</th>
                                    <th class="py-2 text-center px-2 w-14">Qty</th>
                                    <th class="py-2 text-right px-2 w-24">Unit (RM)</th>
                                    <th class="py-2 text-right px-2 w-28">Amount (RM)</th>
                                </tr>
                            </thead>
                            <tbody id="prevItemsBody" class="divide-y divide-gray-200 text-xs">
                                <!-- Rendered via JS -->
                            </tbody>
                        </table>
                    </div>

                    <!-- Bottom Financials, Signatures & Legal Terms -->
                    <div>
                        <div class="flex justify-between items-start border-t-2 border-gray-300 pt-3.5 mb-5 gap-6">
                            <!-- Left: Bank Transfer & Warranty -->
                            <div class="w-1/2 text-[10px] text-gray-600 space-y-1 bg-gray-50 p-3 rounded-lg border border-gray-200">
                                <p class="font-bold text-gray-900 uppercase tracking-wider text-[9px] border-b border-gray-200 pb-1 mb-1">Official Payment &amp; Bank Details</p>
                                <p><span class="font-semibold text-gray-700">Bank:</span> <span id="prevBankName">Maybank / Bank Islam</span></p>
                                <p><span class="font-semibold text-gray-700">Account No:</span> <span id="prevBankAcc" class="font-mono font-bold text-gray-900">5540-XXXX-XXXX</span></p>
                                <p><span class="font-semibold text-gray-700">Holder:</span> <span id="prevBankHolder">SS DYNAMIC TELECOMMUNICATION</span></p>
                                <p class="pt-1"><span class="font-semibold text-gray-700">Warranty Coverage:</span> <span id="prevWarranty" class="font-bold text-red-600">30 Days Warranty</span></p>
                            </div>

                            <!-- Right: Financial Totals -->
                            <div class="w-1/2 space-y-1.5 text-xs text-right">
                                <div class="flex justify-between text-gray-600">
                                    <span>Subtotal:</span>
                                    <span id="summarySubtotal" class="font-mono font-semibold">RM 0.00</span>
                                </div>
                                <div class="flex justify-between text-gray-600">
                                    <span>Discount:</span>
                                    <span id="summaryDiscount" class="font-mono text-amber-600">- RM 0.00</span>
                                </div>
                                <div class="flex justify-between font-bold text-gray-800 border-t border-gray-200 pt-1">
                                    <span>Net Total:</span>
                                    <span id="summaryNetTotal" class="font-mono">RM 0.00</span>
                                </div>
                                <div class="flex justify-between text-gray-600">
                                    <span>Paid / Deposit:</span>
                                    <span id="summaryDeposit" class="font-mono text-emerald-600">- RM 0.00</span>
                                </div>
                                <div class="flex justify-between text-sm font-black border-t-2 border-zinc-900 pt-1.5 text-gray-900">
                                    <span id="balanceLabel">Balance Due:</span>
                                    <span id="summaryBalance" class="font-mono text-red-600">RM 0.00</span>
                                </div>
                            </div>
                        </div>

                        <!-- Signature Row -->
                        <div class="grid grid-cols-2 gap-8 mb-4 pt-2">
                            <div class="text-center">
                                <div class="h-12 flex items-end justify-center border-b border-gray-400 pb-1">
                                    <img id="prevSignatureImg" class="max-h-11 hidden" alt="Customer Signature">
                                </div>
                                <p class="text-[9px] font-bold text-gray-600 uppercase mt-1">Customer Acknowledgement / Signature</p>
                            </div>
                            <div class="text-center">
                                <div class="h-12 flex items-end justify-center border-b border-gray-400 pb-1">
                                    <span class="font-mono text-[10px] font-bold text-red-600 tracking-wider">VERIFIED &bull; SS DYNAMIC FIX</span>
                                </div>
                                <p class="text-[9px] font-bold text-gray-600 uppercase mt-1">Authorized Technician / Company Stamp</p>
                            </div>
                        </div>

                        <!-- Terms & Conditions -->
                        <div class="border-t border-gray-200 pt-2.5 text-[9px] text-gray-500 space-y-1">
                            <p class="font-bold text-gray-700 uppercase">Terms &amp; Warranty Conditions:</p>
                            <ol class="list-decimal list-inside space-y-0.5 leading-tight">
                                <li>Hardware warranty strictly covers manufacturer defects on replaced components. Liquid ingress, physical impact, cracked glass, or tampered warranty seals void all coverage.</li>
                                <li>SS Dynamic Fix is not liable for data loss during hardware/software repair; customers are advised to back up personal data prior to servicing.</li>
                                <li>Devices left uncollected beyond 30 days after completion notification may incur storage charges or component disposal.</li>
                            </ol>
                            <div class="pt-2 text-center text-gray-400 text-[8px] uppercase tracking-widest font-bold">
                                *** Thank You For Choosing SS Dynamic Fix &mdash; Precision Hardware Engineering ***
                            </div>
                        </div>
                    </div>

                </div>
            </div>
        </section>

    </main>

    <!-- MODAL 1: Saved Records History Ledger -->
    <div id="historyModal" class="no-print fixed inset-0 bg-black/80 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-brandGray border border-zinc-700 rounded-2xl max-w-3xl w-full p-5 shadow-2xl space-y-4">
            <div class="flex justify-between items-center border-b border-zinc-800 pb-3">
                <h3 class="text-base font-bold text-white flex items-center gap-2">
                    <i class="fa-solid fa-database text-brandRed"></i> Saved Invoices, Receipts &amp; Quotations
                </h3>
                <button type="button" onclick="toggleHistoryModal()" class="text-gray-400 hover:text-white text-lg">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div class="flex gap-2">
                <input type="text" id="historySearch" oninput="renderHistoryList()" placeholder="Search by Reference No, Customer Name, Phone, or Device Model..." class="w-full bg-black/70 border border-zinc-700 text-white rounded-lg px-3 py-2 text-xs focus:border-brandRed focus:outline-none">
                <button type="button" onclick="exportAllHistoryCSV()" class="bg-teal-700 hover:bg-teal-600 text-white px-3 py-2 rounded-lg text-xs font-bold whitespace-nowrap">
                    <i class="fa-solid fa-file-csv mr-1"></i> Export All CSV
                </button>
            </div>
            <div id="historyListContainer" class="max-h-80 overflow-y-auto space-y-2 pr-1">
                <!-- Populated via JS -->
            </div>
        </div>
    </div>

    <!-- MODAL 2: Bank & Shop Configuration -->
    <div id="settingsModal" class="no-print fixed inset-0 bg-black/80 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bg-brandGray border border-zinc-700 rounded-2xl max-w-md w-full p-5 shadow-2xl space-y-4">
            <div class="flex justify-between items-center border-b border-zinc-800 pb-3">
                <h3 class="text-base font-bold text-white flex items-center gap-2">
                    <i class="fa-solid fa-building-columns text-brandRed"></i> Shop Payment Account Setup
                </h3>
                <button type="button" onclick="toggleSettingsModal()" class="text-gray-400 hover:text-white text-lg">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div class="space-y-3 text-xs">
                <div>
                    <label class="block text-gray-400 mb-1">Bank Name</label>
                    <input type="text" id="cfgBankName" value="Maybank / Bank Islam" class="w-full bg-black/70 border border-zinc-700 text-white rounded-lg px-3 py-2">
                </div>
                <div>
                    <label class="block text-gray-400 mb-1">Account Number</label>
                    <input type="text" id="cfgBankAcc" value="5540-XXXX-XXXX" class="w-full bg-black/70 border border-zinc-700 text-white font-mono rounded-lg px-3 py-2">
                </div>
                <div>
                    <label class="block text-gray-400 mb-1">Account Holder Name</label>
                    <input type="text" id="cfgBankHolder" value="SS DYNAMIC TELECOMMUNICATION" class="w-full bg-black/70 border border-zinc-700 text-white rounded-lg px-3 py-2">
                </div>
            </div>
            <div class="flex justify-end gap-2 pt-2">
                <button type="button" onclick="saveBankSettings()" class="bg-brandRed hover:bg-brandRedDark text-white px-4 py-2 rounded-lg text-xs font-bold">Save &amp; Apply</button>
            </div>
        </div>
    </div>

    <!-- Toast Notification -->
    <div id="toast" class="no-print fixed bottom-5 right-5 bg-zinc-900 border border-brandRed/60 text-white px-4 py-3 rounded-xl shadow-2xl transition-all duration-300 transform translate-y-24 opacity-0 z-50 flex items-center gap-3">
        <i class="fa-solid fa-circle-check text-brandRed text-base"></i>
        <span id="toastMsg" class="text-xs font-semibold">Notification</span>
    </div>

    <!-- Core Application Engine -->
    <script>
        const STORAGE_DRAFT_KEY = 'ss_dynamic_fix_active_draft_v2';
        const STORAGE_HISTORY_KEY = 'ss_dynamic_fix_records_v2';
        const STORAGE_SETTINGS_KEY = 'ss_dynamic_fix_settings_v2';

        let itemIndex = 0;
        let isDrawing = false;
        let sigCanvas, sigCtx;

        document.addEventListener('DOMContentLoaded', () => {
            initSignaturePad();
            loadBankSettings();
            updateHistoryBadge();

            const savedDraft = localStorage.getItem(STORAGE_DRAFT_KEY);
            if (savedDraft) {
                try {
                    restoreStateFromObject(JSON.parse(savedDraft));
                } catch (e) {
                    initFreshDocument();
                }
            } else {
                initFreshDocument();
            }
        });

        function initFreshDocument() {
            document.getElementById('docDate').value = new Date().toISOString().split('T')[0];
            regenerateID();
            document.getElementById('itemsContainer').innerHTML = '';
            addItemRow('LCD Screen Replacement & Internal Cleaning', 1, 150.00);
            clearSignature();
            updatePreview();
        }

        function handleDocTypeChange() {
            regenerateID();
            updatePreview();
        }

        function regenerateID() {
            const docType = document.getElementById('docType').value;
            let prefix = 'INV';
            if (docType === 'OFFICIAL RECEIPT') prefix = 'REC';
            else if (docType === 'QUOTATION') prefix = 'QUO';
            else if (docType === 'JOB SHEET') prefix = 'JOB';

            const dateStr = new Date().toISOString().slice(2, 10).replace(/-/g, '');
            const rand = Math.floor(1000 + Math.random() * 9000);
            document.getElementById('invNo').value = `${prefix}-${dateStr}-${rand}`;
            updatePreview();
        }

        function resetForm() {
            if (!confirm('Start a fresh blank document? Make sure you clicked "Save Record" if you want to keep the current one in your ledger.')) return;
            localStorage.removeItem(STORAGE_DRAFT_KEY);
            document.getElementById('invoiceForm').reset();
            initFreshDocument();
            showToast('New blank document initialized');
        }

        // Auto-Sync Deposit when status switched to PAID IN FULL
        function handlePaymentStatusChange() {
            const status = document.getElementById('paymentStatus').value;
            if (status === 'PAID') {
                const { netTotal } = calculateTotals();
                document.getElementById('depositAmount').value = netTotal.toFixed(2);
                if (document.getElementById('docType').value === 'INVOICE') {
                    document.getElementById('docType').value = 'OFFICIAL RECEIPT';
                    regenerateID();
                }
            }
            updatePreview();
        }

        // Line Items Management
        function addItemRow(desc = '', qty = 1, price = 0.00) {
            itemIndex++;
            const container = document.getElementById('itemsContainer');
            const row = document.createElement('div');
            row.className = 'item-row grid grid-cols-12 gap-1.5 items-center bg-black/50 p-2 rounded-lg border border-zinc-800 text-xs';
            row.id = `itemRow_${itemIndex}`;
            
            row.innerHTML = `
                <div class="col-span-6">
                    <input type="text" placeholder="Service / Part Description" value="${desc.replace(/"/g, '&quot;')}" oninput="updatePreview()" class="item-desc w-full bg-black/70 border border-zinc-700 text-white rounded px-2 py-1 text-xs focus:border-brandRed focus:outline-none">
                </div>
                <div class="col-span-2">
                    <input type="number" placeholder="Qty" value="${qty}" min="1" oninput="updatePreview()" class="item-qty w-full bg-black/70 border border-zinc-700 text-white rounded px-1.5 py-1 text-xs text-center font-mono focus:border-brandRed focus:outline-none">
                </div>
                <div class="col-span-3">
                    <input type="number" placeholder="Price" value="${parseFloat(price).toFixed(2)}" min="0" step="0.01" oninput="updatePreview()" class="item-price w-full bg-black/70 border border-zinc-700 text-white rounded px-2 py-1 text-xs text-right font-mono focus:border-brandRed focus:outline-none">
                </div>
                <div class="col-span-1 text-center">
                    <button type="button" onclick="removeItemRow('${row.id}')" class="text-gray-500 hover:text-red-400 transition" title="Remove line">
                        <i class="fa-solid fa-trash-can"></i>
                    </button>
                </div>
            `;
            container.appendChild(row);
            updatePreview();
        }

        function removeItemRow(rowId) {
            const rows = document.querySelectorAll('.item-row');
            if (rows.length <= 1) {
                showToast('At least one line item is required.');
                return;
            }
            document.getElementById(rowId).remove();
            updatePreview();
        }

        function calculateTotals() {
            const itemRows = document.querySelectorAll('.item-row');
            let subtotal = 0;
            const items = [];

            itemRows.forEach(row => {
                const desc = row.querySelector('.item-desc').value || 'Hardware Repair Service';
                const qty = Math.max(1, parseInt(row.querySelector('.item-qty').value) || 1);
                const price = Math.max(0, parseFloat(row.querySelector('.item-price').value) || 0);
                const lineTotal = qty * price;
                subtotal += lineTotal;
                items.push({ desc, qty, price, lineTotal });
            });

            const discount = Math.max(0, parseFloat(document.getElementById('discountAmount').value) || 0);
            const deposit = Math.max(0, parseFloat(document.getElementById('depositAmount').value) || 0);
            const netTotal = Math.max(0, subtotal - discount);
            const rawDiff = netTotal - deposit;

            return { items, subtotal, discount, netTotal, deposit, rawDiff };
        }

        // Realtime Preview & Auto-Save Engine
        function updatePreview() {
            const docType = document.getElementById('docType').value;
            const invNo = document.getElementById('invNo').value;
            const rawDate = document.getElementById('docDate').value;
            const formattedDate = rawDate ? rawDate.split('-').reverse().join('/') : new Date().toLocaleDateString('en-GB');

            const name = document.getElementById('clientName').value || 'Walk-In Customer';
            const phone = document.getElementById('clientPhone').value || '+601XXXXXXXX';
            const email = document.getElementById('clientEmail').value || '';

            const deviceType = document.getElementById('deviceType').value;
            const brand = document.getElementById('deviceBrand').value || '-';
            const model = document.getElementById('deviceModel').value || '-';
            const codeModel = document.getElementById('codeModel').value || '-';
            const condition = document.getElementById('deviceCondition').value.trim();

            const warranty = document.getElementById('warranty').value;
            const payStatus = document.getElementById('paymentStatus').value;
            const payMethod = document.getElementById('paymentMethod').value;

            const { items, subtotal, discount, netTotal, deposit, rawDiff } = calculateTotals();

            // Render Table
            const tbody = document.getElementById('prevItemsBody');
            tbody.innerHTML = '';
            items.forEach((item, idx) => {
                const tr = document.createElement('tr');
                tr.innerHTML = `
                    <td class="py-2 px-2 font-mono text-gray-500">${idx + 1}</td>
                    <td class="py-2 px-2 font-semibold text-gray-900">${item.desc}</td>
                    <td class="py-2 text-center px-2 font-mono text-gray-700">${item.qty}</td>
                    <td class="py-2 text-right px-2 font-mono text-gray-700">${item.price.toFixed(2)}</td>
                    <td class="py-2 text-right px-2 font-mono font-bold text-gray-900">${item.lineTotal.toFixed(2)}</td>
                `;
                tbody.appendChild(tr);
            });

            // Bind Header & Customer Info
            document.getElementById('prevDocType').innerText = docType;
            document.getElementById('prevInvNo').innerText = `#${invNo}`;
            document.getElementById('prevDate').innerText = `Date: ${formattedDate}`;
            document.getElementById('prevPayMethod').innerText = payMethod;

            document.getElementById('prevClientName').innerText = name;
            document.getElementById('prevClientPhone').innerText = phone;
            document.getElementById('prevClientEmail').innerText = email;

            // Bind Device Specs
            document.getElementById('prevDeviceType').innerText = deviceType;
            document.getElementById('prevBrand').innerText = brand;
            document.getElementById('prevModel').innerText = model;
            document.getElementById('prevCodeModel').innerText = codeModel;

            const condRow = document.getElementById('prevConditionRow');
            if (condition) {
                condRow.classList.remove('hidden');
                document.getElementById('prevConditionText').innerText = condition;
            } else {
                condRow.classList.add('hidden');
            }

            // Bind Warranty
            document.getElementById('prevWarranty').innerText = warranty;
            document.getElementById('prevWarrantyTop').innerText = warranty;

            // Bind Financial Summary
            document.getElementById('summarySubtotal').innerText = `RM ${subtotal.toFixed(2)}`;
            document.getElementById('summaryDiscount').innerText = `- RM ${discount.toFixed(2)}`;
            document.getElementById('summaryNetTotal').innerText = `RM ${netTotal.toFixed(2)}`;
            document.getElementById('summaryDeposit').innerText = `- RM ${deposit.toFixed(2)}`;

            const balLabel = document.getElementById('balanceLabel');
            const balVal = document.getElementById('summaryBalance');
            if (rawDiff < 0) {
                balLabel.innerText = 'Change Due:';
                balVal.innerText = `RM ${Math.abs(rawDiff).toFixed(2)}`;
                balVal.className = 'font-mono text-emerald-600';
            } else {
                balLabel.innerText = 'Balance Due:';
                balVal.innerText = `RM ${rawDiff.toFixed(2)}`;
                balVal.className = rawDiff === 0 ? 'font-mono text-emerald-600' : 'font-mono text-red-600';
            }

            // Status Badge Styling
            const badge = document.getElementById('prevBadge');
            if (payStatus === 'PAID') {
                badge.className = 'inline-block px-3.5 py-1 rounded-full text-[10px] font-black bg-emerald-100 text-emerald-800 border border-emerald-300';
                badge.innerText = 'PAID IN FULL';
            } else if (payStatus === 'PARTIAL') {
                badge.className = 'inline-block px-3.5 py-1 rounded-full text-[10px] font-black bg-amber-100 text-amber-800 border border-amber-300';
                badge.innerText = `DEPOSIT PAID (RM ${deposit.toFixed(2)})`;
            } else {
                badge.className = 'inline-block px-3.5 py-1 rounded-full text-[10px] font-black bg-red-100 text-red-700 border border-red-300';
                badge.innerText = 'UNPAID';
            }

            autoSaveDraft();
        }

        // State Serialization & Auto-Sync
        function getCurrentStateObject() {
            const { items, subtotal, discount, netTotal, deposit, rawDiff } = calculateTotals();
            return {
                docType: document.getElementById('docType').value,
                invNo: document.getElementById('invNo').value,
                docDate: document.getElementById('docDate').value,
                clientName: document.getElementById('clientName').value,
                clientPhone: document.getElementById('clientPhone').value,
                clientEmail: document.getElementById('clientEmail').value,
                deviceType: document.getElementById('deviceType').value,
                deviceBrand: document.getElementById('deviceBrand').value,
                deviceModel: document.getElementById('deviceModel').value,
                codeModel: document.getElementById('codeModel').value,
                deviceCondition: document.getElementById('deviceCondition').value,
                warranty: document.getElementById('warranty').value,
                paymentStatus: document.getElementById('paymentStatus').value,
                paymentMethod: document.getElementById('paymentMethod').value,
                depositAmount: document.getElementById('depositAmount').value,
                discountAmount: document.getElementById('discountAmount').value,
                items,
                netTotal,
                balanceDue: Math.max(0, rawDiff),
                savedAt: new Date().toISOString()
            };
        }

        function restoreStateFromObject(data) {
            document.getElementById('docType').value = data.docType || 'INVOICE';
            document.getElementById('invNo').value = data.invNo || '';
            document.getElementById('docDate').value = data.docDate || new Date().toISOString().split('T')[0];
            document.getElementById('clientName').value = data.clientName || '';
            document.getElementById('clientPhone').value = data.clientPhone || '';
            document.getElementById('clientEmail').value = data.clientEmail || '';
            document.getElementById('deviceType').value = data.deviceType || '📱 Smartphone';
            document.getElementById('deviceBrand').value = data.deviceBrand || '';
            document.getElementById('deviceModel').value = data.deviceModel || '';
            document.getElementById('codeModel').value = data.codeModel || '';
            document.getElementById('deviceCondition').value = data.deviceCondition || '';
            document.getElementById('warranty').value = data.warranty || '30 Days Warranty';
            document.getElementById('paymentStatus').value = data.paymentStatus || 'UNPAID';
            document.getElementById('paymentMethod').value = data.paymentMethod || 'Cash / Tunai';
            document.getElementById('depositAmount').value = data.depositAmount || '0.00';
            document.getElementById('discountAmount').value = data.discountAmount || '0.00';

            document.getElementById('itemsContainer').innerHTML = '';
            if (data.items && data.items.length > 0) {
                data.items.forEach(item => addItemRow(item.desc, item.qty, item.price));
            } else {
                addItemRow('Hardware Diagnostic & Repair', 1, 0);
            }
            updatePreview();
        }

        function autoSaveDraft() {
            localStorage.setItem(STORAGE_DRAFT_KEY, JSON.stringify(getCurrentStateObject()));
        }

        // Records Ledger Management
        function getRecordsList() {
            try {
                return JSON.parse(localStorage.getItem(STORAGE_HISTORY_KEY)) || [];
            } catch {
                return [];
            }
        }

        function saveCurrentRecord() {
            const state = getCurrentStateObject();
            const records = getRecordsList();
            const existingIdx = records.findIndex(r => r.invNo === state.invNo);
            if (existingIdx > -1) {
                records[existingIdx] = state;
            } else {
                records.unshift(state);
            }
            localStorage.setItem(STORAGE_HISTORY_KEY, JSON.stringify(records));
            updateHistoryBadge();
            showToast(`Saved ${state.docType} #${state.invNo} to ledger`);
        }

        function updateHistoryBadge() {
            document.getElementById('historyCountBadge').innerText = getRecordsList().length;
        }

        function toggleHistoryModal() {
            const modal = document.getElementById('historyModal');
            if (modal.classList.contains('hidden')) {
                modal.classList.remove('hidden');
                modal.classList.add('flex');
                renderHistoryList();
            } else {
                modal.classList.add('hidden');
                modal.classList.remove('flex');
            }
        }

        function renderHistoryList() {
            const query = (document.getElementById('historySearch').value || '').toLowerCase();
            const records = getRecordsList().filter(r =>
                (r.invNo || '').toLowerCase().includes(query) ||
                (r.clientName || '').toLowerCase().includes(query) ||
                (r.clientPhone || '').toLowerCase().includes(query) ||
                (r.deviceModel || '').toLowerCase().includes(query)
            );

            const container = document.getElementById('historyListContainer');
            if (records.length === 0) {
                container.innerHTML = `<p class="text-center text-gray-500 text-xs py-8">No saved records found. Click "Save Record" on the main panel to store invoices.</p>`;
                return;
            }

            container.innerHTML = records.map(r => `
                <div class="bg-black/60 border border-zinc-800 p-3 rounded-xl flex flex-col sm:flex-row justify-between items-start sm:items-center gap-2">
                    <div>
                        <div class="flex items-center gap-2">
                            <span class="font-mono font-bold text-red-400 text-xs">#${r.invNo}</span>
                            <span class="text-[10px] px-2 py-0.5 rounded bg-zinc-800 text-gray-300 font-bold">${r.docType}</span>
                            <span class="text-[10px] px-2 py-0.5 rounded font-bold ${r.paymentStatus === 'PAID' ? 'bg-emerald-950 text-emerald-400' : 'bg-red-950 text-red-400'}">${r.paymentStatus}</span>
                        </div>
                        <p class="text-xs font-bold text-white mt-1">${r.clientName || 'Walk-In Customer'} <span class="text-gray-400 font-mono font-normal">(${r.clientPhone || '-'})</span></p>
                        <p class="text-[11px] text-gray-400">${r.deviceBrand || ''} ${r.deviceModel || ''} &bull; Total: <strong class="text-gray-200 font-mono">RM ${Number(r.netTotal || 0).toFixed(2)}</strong></p>
                    </div>
                    <div class="flex gap-1.5">
                        <button type="button" onclick="loadRecordById('${r.invNo}')" class="bg-brandRed hover:bg-brandRedDark text-white px-3 py-1.5 rounded-lg text-xs font-bold">Load</button>
                        <button type="button" onclick="deleteRecordById('${r.invNo}')" class="bg-zinc-800 hover:bg-red-950 text-gray-400 hover:text-red-400 px-2.5 py-1.5 rounded-lg text-xs"><i class="fa-solid fa-trash"></i></button>
                    </div>
                </div>
            `).join('');
        }

        function loadRecordById(invNo) {
            const record = getRecordsList().find(r => r.invNo === invNo);
            if (record) {
                restoreStateFromObject(record);
                toggleHistoryModal();
                showToast(`Loaded #${invNo}`);
            }
        }

        function deleteRecordById(invNo) {
            const updated = getRecordsList().filter(r => r.invNo !== invNo);
            localStorage.setItem(STORAGE_HISTORY_KEY, JSON.stringify(updated));
            updateHistoryBadge();
            renderHistoryList();
            showToast(`Deleted #${invNo}`);
        }

        // Bank Settings Modal
        function toggleSettingsModal() {
            const modal = document.getElementById('settingsModal');
            modal.classList.toggle('hidden');
            modal.classList.toggle('flex');
        }

        function saveBankSettings() {
            const settings = {
                bankName: document.getElementById('cfgBankName').value,
                bankAcc: document.getElementById('cfgBankAcc').value,
                bankHolder: document.getElementById('cfgBankHolder').value
            };
            localStorage.setItem(STORAGE_SETTINGS_KEY, JSON.stringify(settings));
            loadBankSettings();
            toggleSettingsModal();
            showToast('Bank account details updated');
        }

        function loadBankSettings() {
            try {
                const s = JSON.parse(localStorage.getItem(STORAGE_SETTINGS_KEY));
                if (s) {
                    document.getElementById('cfgBankName').value = s.bankName;
                    document.getElementById('cfgBankAcc').value = s.bankAcc;
                    document.getElementById('cfgBankHolder').value = s.bankHolder;
                    document.getElementById('prevBankName').innerText = s.bankName;
                    document.getElementById('prevBankAcc').innerText = s.bankAcc;
                    document.getElementById('prevBankHolder').innerText = s.bankHolder;
                }
            } catch {}
        }

        // Digital Signature Pad Engine
        function initSignaturePad() {
            sigCanvas = document.getElementById('signaturePad');
            sigCtx = sigCanvas.getContext('2d');
            sigCtx.strokeStyle = '#ef4444';
            sigCtx.lineWidth = 2;
            sigCtx.lineCap = 'round';

            const getCoords = (e) => {
                const rect = sigCanvas.getBoundingClientRect();
                const clientX = e.touches ? e.touches[0].clientX : e.clientX;
                const clientY = e.touches ? e.touches[0].clientY : e.clientY;
                return {
                    x: (clientX - rect.left) * (sigCanvas.width / rect.width),
                    y: (clientY - rect.top) * (sigCanvas.height / rect.height)
                };
            };

            const startDraw = (e) => {
                isDrawing = true;
                const pos = getCoords(e);
                sigCtx.beginPath();
                sigCtx.moveTo(pos.x, pos.y);
            };

            const draw = (e) => {
                if (!isDrawing) return;
                e.preventDefault();
                const pos = getCoords(e);
                sigCtx.lineTo(pos.x, pos.y);
                sigCtx.stroke();
                syncSignatureToPreview();
            };

            const stopDraw = () => { isDrawing = false; };

            sigCanvas.addEventListener('mousedown', startDraw);
            sigCanvas.addEventListener('mousemove', draw);
            window.addEventListener('mouseup', stopDraw);

            sigCanvas.addEventListener('touchstart', startDraw, { passive: false });
            sigCanvas.addEventListener('touchmove', draw, { passive: false });
            sigCanvas.addEventListener('touchend', stopDraw);
        }

        function syncSignatureToPreview() {
            const img = document.getElementById('prevSignatureImg');
            img.src = sigCanvas.toDataURL('image/png');
            img.classList.remove('hidden');
        }

        function clearSignature() {
            if (sigCtx && sigCanvas) {
                sigCtx.clearRect(0, 0, sigCanvas.width, sigCanvas.height);
            }
            const img = document.getElementById('prevSignatureImg');
            img.src = '';
            img.classList.add('hidden');
        }

        // PDF Export Engine
        function generatePDFWorker() {
            const element = document.getElementById('invoiceCanvas');
            const invNo = document.getElementById('invNo').value;
            const clientName = (document.getElementById('clientName').value || 'Customer').replace(/\s+/g, '_');

            const opt = {
                margin: 0,
                filename: `${invNo}_${clientName}.pdf`,
                image: { type: 'jpeg', quality: 0.98 },
                html2canvas: { scale: 2.5, useCORS: true, logging: false },
                jsPDF: { unit: 'mm', format: 'a4', orientation: 'portrait' }
            };
            return html2pdf().set(opt).from(element);
        }

        function downloadPDF() {
            saveCurrentRecord();
            showToast('Generating High-Resolution A4 PDF...');
            generatePDFWorker().save().then(() => {
                showToast('PDF downloaded & record saved!');
            });
        }

        // Word (.doc) Export
        function exportToWord() {
            saveCurrentRecord();
            const content = document.getElementById('invoiceCanvas').innerHTML;
            const invNo = document.getElementById('invNo').value;
            const html = `
                <html xmlns:o='urn:schemas-microsoft-com:office:office' xmlns:w='urn:schemas-microsoft-com:office:word' xmlns='http://www.w3.org/TR/REC-html40'>
                <head><meta charset='utf-8'><title>${invNo}</title>
                <style>body{font-family:Arial,sans-serif;font-size:11pt;} table{width:100%;border-collapse:collapse;} th,td{border:1px solid #ccc;padding:6px;}</style>
                </head><body>${content}</body></html>`;
            const blob = new Blob(['\ufeff', html], { type: 'application/msword' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `${invNo}_SS_Dynamic_Fix.doc`;
            a.click();
            URL.revokeObjectURL(url);
            showToast('Word (.doc) document exported!');
        }

        // Excel / CSV Export (Single Document & Full Ledger)
        function exportToExcelCSV() {
            const state = getCurrentStateObject();
            let csv = 'Ref No,Doc Type,Date,Customer,Phone,Device,Model,IMEI/Serial,Item Description,Qty,Unit Price (RM),Line Total (RM),Status,Warranty\n';
            state.items.forEach(item => {
                csv += `"${state.invNo}","${state.docType}","${state.docDate}","${state.clientName}","${state.clientPhone}","${state.deviceBrand}","${state.deviceModel}","${state.codeModel}","${item.desc}",${item.qty},${item.price.toFixed(2)},${item.lineTotal.toFixed(2)},"${state.paymentStatus}","${state.warranty}"\n`;
            });
            triggerCSVDownload(csv, `${state.invNo}_Billing.csv`);
            showToast('Excel CSV exported!');
        }

        function exportAllHistoryCSV() {
            const records = getRecordsList();
            if (!records.length) return showToast('No saved records to export.');
            let csv = 'Ref No,Doc Type,Date,Customer,Phone,Brand,Model,Net Total (RM),Balance Due (RM),Status,Method,Warranty\n';
            records.forEach(r => {
                csv += `"${r.invNo}","${r.docType}","${r.docDate}","${r.clientName}","${r.clientPhone}","${r.deviceBrand}","${r.deviceModel}",${Number(r.netTotal || 0).toFixed(2)},${Number(r.balanceDue || 0).toFixed(2)},"${r.paymentStatus}","${r.paymentMethod}","${r.warranty}"\n`;
            });
            triggerCSVDownload(csv, `SS_Dynamic_Fix_Master_Ledger_${new Date().toISOString().slice(0, 10)}.csv`);
            showToast('Master CSV Ledger exported!');
        }

        function triggerCSVDownload(csvContent, filename) {
            const blob = new Blob(['\ufeff' + csvContent], { type: 'text/csv;charset=utf-8;' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = filename;
            a.click();
            URL.revokeObjectURL(url);
        }

        // WhatsApp PDF + Message Automation
        async function handleWhatsAppDispatch() {
            const rawPhone = document.getElementById('clientPhone').value.trim();
            if (!rawPhone) {
                showToast('Enter customer WhatsApp number first!');
                document.getElementById('clientPhone').focus();
                return;
            }

            saveCurrentRecord();

            let phone = rawPhone.replace(/[^0-9]/g, '');
            if (phone.startsWith('0')) phone = '6' + phone;

            const docType = document.getElementById('docType').value;
            const invNo = document.getElementById('invNo').value;
            const name = document.getElementById('clientName').value || 'Valued Customer';
            const brand = document.getElementById('deviceBrand').value || '';
            const model = document.getElementById('deviceModel').value || '';
            const warranty = document.getElementById('warranty').value;
            const status = document.getElementById('paymentStatus').value;
            const netTotal = document.getElementById('summaryNetTotal').innerText;
            const balance = document.getElementById('summaryBalance').innerText;

            const pdfFileName = `${invNo}_${name.replace(/\s+/g, '_')}.pdf`;

            let msg = `*SS DYNAMIC FIX - OFFICIAL ${docType}*\n`;
            msg += `━━━━━━━━━━━━━━━━━━━━\n`;
            msg += `*Ref No:* #${invNo}\n`;
            msg += `*Customer:* ${name}\n`;
            msg += `*Device:* ${brand} ${model}\n`;
            msg += `*Warranty:* ${warranty}\n`;
            msg += `━━━━━━━━━━━━━━━━━━━━\n`;
            msg += `*Total Amount:* ${netTotal}\n`;
            msg += `*Balance Due:* ${balance}\n`;
            msg += `*Status:* ${status}\n`;
            msg += `━━━━━━━━━━━━━━━━━━━━\n`;
            msg += `Thank you for choosing *SS Dynamic Fix* (Kompleks AG Sentral, Alor Gajah).\n`;
            msg += `Hotline / WhatsApp: +6011-5145 3147`;

            showToast('Compiling PDF & opening WhatsApp...');

            try {
                const pdfBlob = await generatePDFWorker().output('blob');
                const file = new File([pdfBlob], pdfFileName, { type: 'application/pdf' });
                if (navigator.canShare && navigator.canShare({ files: [file] })) {
                    await navigator.share({ files: [file], title: `${docType} #${invNo}`, text: msg });
                    showToast('Shared directly to WhatsApp!');
                    return;
                }
            } catch (err) {
                console.log('Direct file share unavailable on desktop, using download + wa.me fallback.');
            }

            generatePDFWorker().save();
            if (navigator.clipboard) navigator.clipboard.writeText(msg);
            window.open(`https://wa.me/${phone}?text=${encodeURIComponent(msg)}`, '_blank');
            showToast('PDF downloaded & WhatsApp launched!');
        }

        function showToast(message) {
            const toast = document.getElementById('toast');
            document.getElementById('toastMsg').innerText = message;
            toast.classList.remove('translate-y-24', 'opacity-0');
            toast.classList.add('translate-y-0', 'opacity-100');
            clearTimeout(window._toastTimer);
            window._toastTimer = setTimeout(() => {
                toast.classList.remove('translate-y-0', 'opacity-100');
                toast.classList.add('translate-y-24', 'opacity-0');
            }, 3500);
        }
    </script>
</body>
