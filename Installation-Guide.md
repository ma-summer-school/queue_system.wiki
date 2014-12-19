TODO Checking, waiting for details about the installation from Stef & Sakis), (starting with the emulator installation), what else needs to be done?

<br>
Οδηγίες εγκατάστασης σε υπολογιστή με λειτουργικό <b>Linux</b>
<br>
<ul>
	<li>
		Οδηγίες εγκατάστασης του Apache Server
		<ul>
			<li><b>sudo apt-get update</b></li>
			<li><b>sudo apt-get install apache2</b></li>
		</ul>
		Για την ενεργοποίηση της php
		<ul>
			<li><b>sudo apt-get install php5 libapache2-mod-php5 php5-mcrypt</b></li>
		</ul>
	</li>
	<br>
	<li>
		Οδηγίες εγκατάστασης του emulator
		<br>
		<br><i>Dependencies</i>
		<ul>
			<li>
				Εγκατάσταση του opengl, γράφοντας στο terminal :
				<br>
				<b>sudo apt-get install freeglut3 freeglut3-dev</b>
			</li>
			<li>
				Εγκατάσταση του GLEW, γράφοντας :
				<br>
				<b>sudo apt-get install libglew-dev</b>
			</li>
			<li>
				Εγκατάσταση του libjpng, γράφοντας :
				<br>
				<b>sudo apt-get install libpng12-dev</b>
			</li>
			<li>
				Εγκατάσταση του libjpeg, γράφοντας :
				<br>
				<b>sudo apt-get install libjpeg-dev</b>
			</li>
			<li>
				Εγκατάσταση του zlib, γράφοντας :
				<br>
				<b>sudo apt-get install zlib1g-dev</b>
			</li>
			<li>
				Εγκατάσταση του socat, γράφοντας :
				<br>
				<b>sudo apt-get install socat</b>
			</li>
			<br>
		</ul>
		<i>Για να τρέξετε τον emulator:</i>
		<ul>
			<li><b>git clone https://github.com/hikiko/equmu.git</b></li>
			<li>Αλλάζετε τον τρέχοντα φάκελο εργασίας, γράφοντας
				<br>
				<b>cd equemu/</b>
			</li>
			<li>και πληκτρολογείτε στο terminal 
			<br><b>make</b>
			<br><b>./RUN</b></li>
		</ul>
		<br>
		Μπορείτε εναλλακτικά για την εγκατάσταση του emulator, να κατεβάσετε το <i><a href="https://github.com/ma-summer-school/queue_system/blob/master/install_emulator.sh">αρχείο</a></i> και να το τρέξετε με δικαιώματα διαχειριστή, πληκτρολογώντας στο terminal 
		<br>
		<ul>
			<li><b>chmod +rxw install_emulator</b></li>
			<li><b>./install_emulator.sh</b></li>
		</ul>
	</li>
</ul>