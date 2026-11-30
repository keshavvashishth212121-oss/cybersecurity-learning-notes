# SOC Alert Triage & Remediation Notes (Day 01)

Aaj ke practice session mein maine 4 real-world security alert scenarios aur unke sahi remediation steps samjhe.

---

## Case 1: Internet-Exposed Exchange Mail Server (`CVE-2024-49040`)
* **Scenario:** Penetration testing team ne report kiya ki Exchange mail server (`HQ-MAIL-02`) par `CVE-2024-49040` vulnerability hai aur server Internet-exposed hone ki wajah se breach ho gaya.
* **Root Cause:** Unpatched software vulnerability (CVE) + public Internet exposure.
* **Action Taken:** Ask IT to apply a patch and update Exchange.
* **Key Takeaway:** Sirf passwords change karne se software ki vulnerability band nahi hoti; vendor ka security patch lagana zaroori hai.

---

## Case 2: WordPress Admin Panel Brute-Force Attack
* **Scenario:** Threat actors ne WordPress admin panel par brute-force attack karke login kiya aur main page ko malware links aur gambling ads se replace kar diya.
* **Root Cause:** Weak admin credentials / brute-force protection ki kami.
* **Action Taken:** Change the admin's password to a more secure one (along with restoring from a clean backup and adding MFA/login limits).
* **Key Takeaway:** Brute-force attacks ko rokne ke liye strong password policy aur multi-factor authentication (MFA) sabse pehla defense hai.

---

## Case 3: Cisco Firewall Vulnerability & Ransomware Threat
* **Scenario:** Padosi company par purane Cisco firewall ke exploit hone se ransomware attack hua.
* **Root Cause:** Outdated firewall firmware jisme known CVEs maujood the.
* **Action Taken:** Ensure all corporate firewalls are patched and do not have CVEs.
* **Key Takeaway:** Audit ke naam par firewalls ko disable karna bahut bada risk hai; regular patching hi safest approach hai.

---

## Case 4: Malicious CMD Execution After App Update
* **Scenario:** Ek trusted 3D design software ke recent update ke baad system par achanak malicious CMD commands run hone lagi.
* **Root Cause:** Compromised software update package.
* **Action Taken:** Identified it as a **Supply Chain Attack** coming with the recent update.
* **Key Takeaway:** Trusted software bhi agar update channel ke through compromise ho jaye, toh wo supply chain attack kehlata hai.

---

## Hardening & Remediation Summary
1. **Secure Password Policy:** Brute-force attacks se bachne ke liye strong passwords enforce karna.
2. **Patch Management Policy:** Known CVEs aur exploitation ka risk kam karne ke liye regular updates/patches lagana.
3. **Antivirus / Endpoint Protection:** Common threats jaise USB worms aur data stealers ko rokne ke liye.
4. **Security Training for IT:** Informed IT team systems ko misconfigured ya unprotected chhodne ki galti kam karti hai.
