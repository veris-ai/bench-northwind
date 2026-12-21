FROM ubuntu:24.04
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl git jq python3 python3-pip python3-venv python3-pil poppler-utils tesseract-ocr \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /workspace
RUN apt-get update && apt-get install -y --no-install-recommends libreoffice-writer-nogui libreoffice-calc-nogui libreoffice-impress-nogui fonts-liberation2 fonts-crosextra-carlito fonts-crosextra-caladea fonts-dejavu-core \
    && rm -rf /var/lib/apt/lists/*
RUN pip3 install --no-cache-dir --break-system-packages defusedxml==0.7.1 formulas==1.3.4 html2text==2025.4.15 lxml==6.1.3 matplotlib==3.11.2 'markitdown[pptx]==0.1.8' openpyxl==3.1.5 pandas==3.0.6 pdf2image==1.17.0 pdfplumber==0.11.10 pillow==13.0.0 pymupdf==1.28.2 pypdf==6.21.4 pytesseract==0.3.13 python-docx==1.2.0 python-pptx==1.0.2 reportlab==5.0.1
RUN sh -c 'touch "$1"' session-baseline /tmp/.veris-session-baseline
