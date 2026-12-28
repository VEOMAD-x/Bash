
المرحلة 1: تثبيت بوابة Whonix-Gateway

مكان التنفيذ: الطرفية (Terminal) في نظام فيدورا الأساسي (Fedora Host)
1. حمّل أرشيف Whonix-Gateway CLI الخاص بـ KVM من صفحة Whonix KVM.
2. افتح الطرفية داخل مجلد التنزيلات في فيدورا ونفذ الأوامر التالية:
bash
# فك الضغط عن الملف المحمل
tar -xvf Whonix-Gateway*.libvirt.xz

# تعريف الشبكة الخارجية والداخلية المعزولة
sudo virsh -c qemu:///system net-define Whonix_external*.xml
sudo virsh -c qemu:///system net-define Whonix_internal*.xml

# تشغيل الشبكات وجعلها تعمل تلقائياً
sudo virsh -c qemu:///system net-start Whonix-External
sudo virsh -c qemu:///system net-autostart Whonix-External
sudo virsh -c qemu:///system net-start Whonix-Internal
sudo virsh -c qemu:///system net-autostart Whonix-Internal

# نقل ملف القرص الصلب وتعريف البوابة في Virt-Manager
sudo mv Whonix-Gateway*.qcow2 /var/lib/libvirt/images/Whonix-Gateway.qcow2
sudo virsh -c qemu:///system define Whonix-Gateway*.xml
Use code with caution.

المرحلة 2: عزل نظام كالي عن النظام الأساسي

مكان التنفيذ: واجهة برنامج Virt-Manager داخل فيدورا (بدون أوامر)
تأكد أن جهاز Kali Linux مغلق تماماً (Shut Off)، ثم افتح نافذته واضغط على أيقونة المعلومات (i) في الأعلى، وطبق التالي:
1. عزل الشبكة (الأهم):
	• اختر NIC من القائمة الجانبية.
	• غيّر خيار Network source إلى: Virtual network 'Whonix-Internal' : Isolated network.
	• اضغط Apply.
2. منع النسخ واللصق ومشاركة الملفات:
	• ابحث عن Channel (spice) في القائمة الجانبية واضغط Remove لحذفه.
3. تقليل سطح الهجوم (اختياري ومستحسن):
	• احذف Sound و USB Redirector بالضغط على Remove.
4. توفير الرام (اختياري):
	• اذهب إلى جهاز Whonix-Gateway في Virt-Manager، ومن إعدادات Memory خفّض الرام إلى 512 MB أو 768 MB.

المرحلة 3: تشغيل البوابة وضبط الشبكة الثابتة في كالي


الخطوة أ: تشغيل البوابة

مكان التنفيذ: شاشة جهاز Whonix-Gateway داخل Virt-Manager
1. شغّل جهاز Whonix-Gateway.
2. سجل الدخول بالبيانات الافتراضية:
	• اسم المستخدم: user
	• كلمة المرور: changeme
3. انتظر حتى تنتهي أداة الاتصال من تحميل شبكة Tor وتظهر رسالة: Bootstrapped 100% (اتركها تعمل في الخلفية).

الخطوة ب: ضبط IP ثابت وتغيير التوقيت

مكان التنفيذ: الطرفية (Terminal) داخل نظام Kali Linux
1. شغّل جهاز Kali Linux وافتح الطرفية بداخله.
2. تحقق أولاً من اسم الاتصال النشط وكرت الشبكة:
bash
nmcli con show
Use code with caution.
(غالباً سيكون اسم الاتصال "Wired connection 1").
3. طبّق إعدادات الـ IP الثابت والـ DNS مباشرة عبر NetworkManager (هذا يمنع تعارض النظام الحديث مع الملفات القديمة):
bash
sudo nmcli con mod "Wired connection 1" ipv4.addresses 10.152.152.11/18 ipv4.gateway 10.152.152.10 ipv4.dns 10.152.152.10 ipv4.method manual
sudo nmcli con up "Wired connection 1"
Use code with caution.
4. اضبط المنطقة الزمنية على التوقيت العالمي (UTC) لمنع كشف موقعك الجغرافي من خلال الساعة:
bash
sudo timedatectl set-timezone UTC
Use code with caution.

المرحلة 4: اختبارات التأكد من نجاح العزل وعدم التسريب

مكان التنفيذ: الطرفية (Terminal) داخل نظام Kali Linux
نفذ هذه الأوامر الثلاثة للتحقق من نجاح العملية:
1. فحص اتصال Tor (الرابط الصحيح):
bash
curl -s https://check.torproject.org/api/ip
Use code with caution.
• النتيجة الصحيحة: يجب أن يظهر {"IsTor":true,"IP":"..."} مع عنوان IP أجنبي تابع لعقدة Tor.
2. فحص تسريب الـ DNS:
bash
nslookup whoami.akamai.net
Use code with caution.
• النتيجة الصحيحة: يظهر Server: 10.152.152.10 وعنوان خارجي تابع لشبكة Tor.
3. فحص حظر البروتوكولات غير المدعومة (UDP/ICMP):
bash
ping -c 3 8.8.8.8
Use code with caution.
• النتيجة الصحيحة: يجب أن يفشل الاتصال (100% packet loss)؛ فشل الـ Ping يثبت أن بوابة Whonix تحظر أي اتصال خارج مسار Tor.

printf "<network>\n  <name>Whonix-External</name>\n  <forward mode='nat'/>\n  <bridge name='virbr1' stp='on' delay='0'/>\n  <ip address='10.0.2.2' netmask='255.255.255.0'>\n    <dhcp>\n      <range start='10.0.2.15' end='10.0.2.254'/>\n    </dhcp>\n  </ip>\n</network>\n" > /tmp/Whonix-External.xml

printf "<network>\n  <name>Whonix-Internal</name>\n  <bridge name='virbr2' stp='on' delay='0'/>\n</network>\n" > /tmp/Whonix-Internal.xml

sudo virsh -c qemu:///system net-define /tmp/Whonix-External.xml
sudo virsh -c qemu:///system net-define /tmp/Whonix-Internal.xml
sudo virsh -c qemu:///system net-start Whonix-External
sudo virsh -c qemu:///system net-autostart Whonix-External
sudo virsh -c qemu:///system net-start Whonix-Internal
sudo virsh -c qemu:///system net-autostart Whonix-Internal




cat << 'EOF' > /tmp/Whonix-External.xml
<network>
  <name>Whonix-External</name>
  <forward mode='nat'/>
  <bridge name='virbr1' stp='on' delay='0'/>
  <ip address='10.0.2.2' netmask='255.255.255.0'>
    <dhcp>
      <range start='10.0.2.15' end='10.0.2.254'/>
    </dhcp>
  </ip>
</network>
EOF

cat << 'EOF' > /tmp/Whonix-Internal.xml
<network>
  <name>Whonix-Internal</name>
  <bridge name='virbr2' stp='on' delay='0'/>
</network>
EOF

sudo virsh -c qemu:///system net-define /tmp/Whonix-External.xml
sudo virsh -c qemu:///system net-define /tmp/Whonix-Internal.xml
sudo virsh -c qemu:///system net-start Whonix-External
sudo virsh -c qemu:///system net-autostart Whonix-External
sudo virsh -c qemu:///system net-start Whonix-Internal
sudo virsh -c qemu:///system net-autostart Whonix-Internal

# 1. نقل صورة القرص الصلب للبوابة (تجاهل الخطأ إن كنت نقلتها مسبقاً)
sudo mv ~/Downloads/Whonix-Gateway-CLI-*.qcow2 /var/lib/libvirt/images/Whonix-Gateway.qcow2 2>/dev/null

# 2. تحديث مسار الصورة وتعريف البوابة في Virt-Manager
sed -i 's|Whonix-Gateway-CLI-18.2.4.3.Intel_AMD64.qcow2|Whonix-Gateway.qcow2|g' ~/Downloads/Whonix-Gateway.xml 2>/dev/null
sudo virsh -c qemu:///system define ~/Downloads/Whonix-Gateway.xml

# 3. حذف ملفات الـ Workstation والأرشيف لتوفير المساحة
rm -f ~/Downloads/Whonix-Workstation* ~/Downloads/Whonix-CLI* ~/Downloads/Whonix-Gateway.xml ~/Downloads/WHONIX_*

# 4. العودة لصدفة fish
exit

