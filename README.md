# Mobil Uygulama SNA NetworkX Projesi - v4 Fixed

Bu sürümde notebookun ilk kod hücresi eksik kütüphaneleri otomatik olarak kontrol eder ve aktif Python ortamına kurar. Bu nedenle `No module named pandas`, `No module named matplotlib` gibi hatalar için ayrıca yeni hücre açmaya gerek yoktur.

## Kullanım

1. `Mobil_Uygulama_SNA_NetworkX_Proje.ipynb` dosyasını Jupyter Notebook, JupyterLab veya VS Code Notebook içinde açın.
2. Menüden **Run All / Tümünü Çalıştır** seçeneğini kullanın.
3. Çıktılar notebook içinde görünecek ve `output/` klasörüne kaydedilecektir.

## Not

İlk çalıştırmada internet bağlantısı gerekebilir çünkü eksik kütüphaneler pip ile kurulacaktır. Kütüphaneler kurulduktan sonra aynı bilgisayarda tekrar kurulum yapılmaz.


## v5 Notu
Bu sürümde NetworkX PageRank fonksiyonunun bazı ortamlarda `scipy` istemesinden kaynaklanan hata giderildi. `scipy` yüklü değilse notebook içindeki saf Python PageRank fonksiyonu otomatik devreye girer.
