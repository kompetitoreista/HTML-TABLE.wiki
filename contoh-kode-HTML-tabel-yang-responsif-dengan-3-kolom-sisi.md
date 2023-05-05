# Contoh kode HTML tabel yang responsif dengan 3 kolom sisi
Berikut adalah contoh kode HTML tabel yang responsif dengan 3 kolom sisi: nomor, item, harga, dan terakhir jumlah. Saya telah menambahkan beberapa gaya CSS untuk membuat tabel terlihat menarik.

<pre><code>
&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;
	&lt;meta name=&quot;viewport&quot; content=&quot;width=device-width, initial-scale=1&quot;&gt;
	&lt;style&gt;
		table {
		  border-collapse: collapse;
		  width: 100%;
		}

		th, td {
		  text-align: left;
		  padding: 8px;
		}

		tr:nth-child(even){background-color: #f2f2f2}

		th {
		  background-color: #4CAF50;
		  color: white;
		}

		@media screen and (max-width: 600px) {
		  table {
		    border: 0;
		  }

		  table caption {
		    font-size: 1.3em;
		  }

		  table thead {
		    border: none;
		    clip: rect(0 0 0 0);
		    height: 1px;
		    margin: -1px;
		    overflow: hidden;
		    padding: 0;
		    position: absolute;
		    width: 1px;
		  }

		  table tr {
		    border-bottom: 3px solid #ddd;
		    display: block;
		    margin-bottom: .625em;
		  }

		  table td {
		    border-bottom: 1px solid #ddd;
		    display: block;
		    font-size: .8em;
		    text-align: right;
		  }

		  table td::before {
		    content: attr(data-label);
		    float: left;
		    font-weight: bold;
		    text-transform: uppercase;
		  }

		  table td:last-child {
		    border-bottom: 0;
		  }
		}
	&lt;/style&gt;
&lt;/head&gt;
&lt;body&gt;

	&lt;table&gt;
		&lt;thead&gt;
			&lt;tr&gt;
				&lt;th&gt;No&lt;/th&gt;
				&lt;th&gt;Item&lt;/th&gt;
				&lt;th&gt;Harga&lt;/th&gt;
				&lt;th&gt;Jumlah&lt;/th&gt;
			&lt;/tr&gt;
		&lt;/thead&gt;
		&lt;tbody&gt;
			&lt;tr&gt;
				&lt;td data-label=&quot;No&quot;&gt;1&lt;/td&gt;
				&lt;td data-label=&quot;Item&quot;&gt;T-shirt&lt;/td&gt;
				&lt;td data-label=&quot;Harga&quot;&gt;$10&lt;/td&gt;
				&lt;td data-label=&quot;Jumlah&quot;&gt;3&lt;/td&gt;
			&lt;/tr&gt;
			&lt;tr&gt;
				&lt;td data-label=&quot;No&quot;&gt;2&lt;/td&gt;
				&lt;td data-label=&quot;Item&quot;&gt;Jeans&lt;/td&gt;
				&lt;td data-label=&quot;Harga&quot;&gt;$30&lt;/td&gt;
				&lt;td data-label=&quot;Jumlah&quot;&gt;1&lt;/td&gt;
			&lt;/tr&gt;
			&lt;tr&gt;
				&lt;td data-label=&quot;No&quot;&gt;3&lt;/td&gt;
				&lt;td data-label=&quot;Item&quot;&gt;Sneakers&lt;/td&gt;
				&lt;td data-label=&quot;Harga&quot;&gt;$50&lt;/td&gt;
				&lt;td data-label=&quot;Jumlah&quot;&gt;2&lt;/td&gt;
			&lt;/tr&gt;
		&lt;/tbody&gt;
		&lt;tfoot&gt;
			&lt;tr&gt;
				&lt;th colspan=&quot;3&quot;&gt;Total&lt;/th&gt;
				&lt;td&gt;$130&lt;/td&gt;
			&lt;/tr&gt;
		&lt;/tfoot&gt;
	&lt;/table&gt;

&lt;/body&gt;
&lt;/html&gt;
</pre></code>

Sebagai contohnya, saya menambahkan warna latar belakang yang bergantian pada setiap baris tabel menggunakan CSS, dan memberikan warna latar belakang dan teks yang berbeda pada header tabel. Selain itu, saya menggunakan properti border-collapse untuk membuat garis-garis batas antar sel terlihat rapi. Dengan kombinasi gaya-gaya ini, tabel akan terlihat lebih menarik dan mudah dibaca pada layar apapun. Selain itu, tambahan meta tag dengan atribut viewport pada head section digunakan untuk membuat tampilan lebih responsif pada perangkat seluler dengan mengatur skala viewport agar sesuai dengan ukuran perangkat.

[https://mscengineering.blogspot.com/](https://mscengineering.blogspot.com/)