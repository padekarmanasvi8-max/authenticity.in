# authenticity.in
Academic Authenticity Validator securely verifies academic documents using hashing, digital signatures, QR scanning, and DigiLocker/NAD APIs, providing fast, transparent, and reliable validation for institutions, employers, and students against forgery.





<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Academic Authenticity Validator</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f3f4f6;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 1rem;
        }
        .container {
            max-width: 48rem;
            width: 100%;
        }
        .shadow-custom {
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
        }
    </style>
</head>
<body class="bg-gray-100 flex items-center justify-center min-h-screen p-4">

    <div class="container mx-auto p-8 bg-white rounded-2xl shadow-custom">
        <header class="text-center mb-10">
            <h1 class="text-3xl sm:text-4xl font-extrabold text-gray-900 mb-2">
                Authenticity Validator for Academia
            </h1>
            <p class="text-base sm:text-lg text-gray-500">
                A Smart India Hackathon solution for problem statement 25029.
            </p>
        </header>

        <!-- Document Upload Section -->
        <div id="upload-section" class="flex flex-col items-center justify-center border-2 border-dashed border-gray-300 rounded-xl p-8 transition-colors duration-200 hover:border-blue-500">
            <svg class="w-16 h-16 text-gray-400 mb-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 16a4 4 0 01-.88-7.903A5 5 0 1115.9 6L16 6a5 5 0 011 9.9M15 13l-3-3m0 0l-3 3m3-3v12"></path>
            </svg>
            <p class="text-gray-600 mb-2 text-center">Drag and drop your document here, or</p>
            <label for="document-upload" class="cursor-pointer bg-blue-600 text-white font-medium py-2 px-6 rounded-full transition-all duration-200 hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2">
                Browse File
            </label>
            <input type="file" id="document-upload" class="hidden" accept=".pdf,.jpeg,.jpg,.png">
            <span id="file-name" class="mt-4 text-sm text-gray-500 truncate w-full text-center">No file selected</span>
        </div>

        <div class="flex justify-center mt-6">
            <button id="verify-button" class="w-full sm:w-auto bg-green-600 text-white font-semibold py-3 px-8 rounded-full transition-all duration-200 hover:bg-green-700 focus:outline-none focus:ring-2 focus:ring-green-500 focus:ring-offset-2 opacity-50 cursor-not-allowed" disabled>
                Verify Document
            </button>
        </div>

        <!-- Result Section -->
        <div id="result-section" class="mt-10 hidden">
            <div id="verification-status" class="flex items-center justify-center p-4 rounded-xl text-white font-semibold mb-4 text-center">
                <!-- Status icon and message will be injected here by JS -->
            </div>
            <div id="verification-details" class="p-6 bg-gray-50 rounded-xl border border-gray-200">
                <p class="font-bold text-lg text-gray-800 mb-2">Verification Details:</p>
                <ul class="list-disc list-inside text-gray-600 space-y-2">
                    <li class="flex items-start">
                        <svg class="w-5 h-5 mr-2 text-blue-500 mt-1 flex-shrink-0" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg">
                            <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm-1-8a1 1 0 102 0V9a1 1 0 10-2 0v1zm1 4a1 1 0 100-2 1 1 0 000 2z" clip-rule="evenodd"></path>
                        </svg>
                        <span class="font-medium text-gray-700">Simulated API Call:</span>
                        <span>This prototype simulates a call to government APIs like NAD and DigiLocker.</span>
                    </li>
                    <li class="flex items-start">
                        <svg class="w-5 h-5 mr-2 text-blue-500 mt-1 flex-shrink-0" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg">
                            <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm-1-8a1 1 0 102 0V9a1 1 0 10-2 0v1zm1 4a1 1 0 100-2 1 1 0 000 2z" clip-rule="evenodd"></path>
                        </svg>
                        <span class="font-medium text-gray-700">Database Cross-Verification:</span>
                        <span>In a real-world scenario, the document's unique ID (e.g., certificate number) would be matched against the official database.</span>
                    </li>
                </ul>
            </div>
        </div>

        <!-- Custom Message Box for alerts -->
        <div id="custom-alert" class="fixed inset-0 bg-gray-900 bg-opacity-75 z-50 flex items-center justify-center hidden transition-opacity duration-300">
            <div class="bg-white p-8 rounded-xl shadow-lg w-full max-w-sm mx-4">
                <h3 id="alert-title" class="text-xl font-bold mb-4 text-gray-800"></h3>
                <p id="alert-message" class="text-gray-600 mb-6"></p>
                <div class="flex justify-end">
                    <button id="alert-close" class="bg-blue-600 text-white font-medium py-2 px-6 rounded-full transition-all duration-200 hover:bg-blue-700">
                        OK
                    </button>
                </div>
            </div>
        </div>

    </div>

    <script>
        const fileInput = document.getElementById('document-upload');
        const dropArea = document.getElementById('upload-section');
        const fileNameSpan = document.getElementById('file-name');
        const verifyButton = document.getElementById('verify-button');
        const resultSection = document.getElementById('result-section');
        const statusDiv = document.getElementById('verification-status');
        const alertBox = document.getElementById('custom-alert');
        const alertTitle = document.getElementById('alert-title');
        const alertMessage = document.getElementById('alert-message');
        const alertCloseButton = document.getElementById('alert-close');
        
        let selectedFile = null;

        // Custom alert function to replace window.alert
        function customAlert(title, message) {
            alertTitle.textContent = title;
            alertMessage.textContent = message;
            alertBox.classList.remove('hidden');
        }

        alertCloseButton.addEventListener('click', () => {
            alertBox.classList.add('hidden');
        });

        // Event listeners for drag-and-drop functionality
        ['dragenter', 'dragover', 'dragleave', 'drop'].forEach(eventName => {
            dropArea.addEventListener(eventName, preventDefaults, false);
        });

        function preventDefaults(e) {
            e.preventDefault();
            e.stopPropagation();
        }

        ['dragenter', 'dragover'].forEach(eventName => {
            dropArea.addEventListener(eventName, highlight, false);
        });

        ['dragleave', 'drop'].forEach(eventName => {
            dropArea.addEventListener(eventName, unhighlight, false);
        });

        function highlight(e) {
            dropArea.classList.add('border-blue-500');
        }

        function unhighlight(e) {
            dropArea.classList.remove('border-blue-500');
        }

        dropArea.addEventListener('drop', handleDrop, false);

        function handleDrop(e) {
            const dt = e.dataTransfer;
            const files = dt.files;
            if (files.length > 0) {
                handleFile(files[0]);
            }
        }

        fileInput.addEventListener('change', (e) => {
            handleFile(e.target.files[0]);
        });

        function handleFile(file) {
            if (file) {
                const allowedTypes = ['application/pdf', 'image/jpeg', 'image/png'];
                if (allowedTypes.includes(file.type)) {
                    selectedFile = file;
                    fileNameSpan.textContent = file.name;
                    verifyButton.disabled = false;
                    verifyButton.classList.remove('opacity-50', 'cursor-not-allowed');
                } else {
                    customAlert("Invalid File Type", "Please upload a PDF, JPEG, or PNG file.");
                    fileInput.value = '';
                    fileNameSpan.textContent = 'No file selected';
                    selectedFile = null;
                    verifyButton.disabled = true;
                    verifyButton.classList.add('opacity-50', 'cursor-not-allowed');
                }
            }
        }

        verifyButton.addEventListener('click', () => {
            if (!selectedFile) {
                customAlert("No File Selected", "Please select a document to verify.");
                return;
            }

            // Simulate the verification process
            simulateVerification();
        });

        function simulateVerification() {
            // Hide the upload section and show the loading state
            dropArea.classList.add('hidden');
            verifyButton.classList.add('hidden');
            resultSection.classList.remove('hidden');

            // Show a loading message
            statusDiv.className = 'flex items-center justify-center p-4 rounded-xl text-white font-semibold mb-4 bg-gray-500';
            statusDiv.innerHTML = `
                <svg class="animate-spin -ml-1 mr-3 h-5 w-5 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                    <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                    <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                </svg>
                <span>Verifying document...</span>
            `;

            // Use a promise to simulate an asynchronous API call
            new Promise(resolve => setTimeout(resolve, 3000))
                .then(() => {
                    // This is where you would integrate with a real backend API.
                    // The result is currently random for demonstration purposes.
                    const isAuthentic = Math.random() > 0.3; // 70% chance of being authentic

                    if (isAuthentic) {
                        statusDiv.className = 'flex items-center justify-center p-4 rounded-xl text-white font-semibold mb-4 bg-green-500';
                        statusDiv.innerHTML = `
                            <svg class="w-6 h-6 mr-3" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg">
                                <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"></path>
                            </svg>
                            <span>Document is authentic and verified.</span>
                        `;
                    } else {
                        statusDiv.className = 'flex items-center justify-center p-4 rounded-xl text-white font-semibold mb-4 bg-red-500';
                        statusDiv.innerHTML = `
                            <svg class="w-6 h-6 mr-3" fill="currentColor" viewBox="0 0 20 20" xmlns="http://www.w3.org/2000/svg">
                                <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM8.707 7.293a1 1 0 00-1.414 1.414L8.586 10l-1.293 1.293a1 1 0 101.414 1.414L10 11.414l1.293 1.293a1 1 0 001.414-1.414L11.414 10l1.293-1.293a1 1 0 00-1.414-1.414L10 8.586 8.707 7.293z" clip-rule="evenodd"></path>
                            </svg>
                            <span>Warning: Document authenticity cannot be verified.</span>
                        `;
                    }
                });
        }
    </script>
</body>
</html>
