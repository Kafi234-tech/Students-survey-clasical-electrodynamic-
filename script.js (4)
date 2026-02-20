// ১. আপনার Public Key দিয়ে ইনিশিয়ালাইজ করুন
(function() {
    emailjs.init({
      publicKey: "3ZdTMdGD7Kwv0Z0EC",
    });
})();

function showPage2() {
    document.getElementById('page1').style.display = 'none';
    document.getElementById('page2').style.display = 'block';
}

document.getElementById('surveyForm').addEventListener('submit', function(e) {
    e.preventDefault();

    const email = document.getElementById('email').value;
    const name = document.getElementById('name').value;
    const college = document.getElementById('college').value;
    const phone = document.getElementById('phone').value;

    // ১ বার সাবমিট চেক
    if (localStorage.getItem(email)) {
        alert("এই ইমেইল দিয়ে একবার সাবমিট করা হয়েছে!");
        return;
    }

    // ইউনিক টোকেন জেনারেট
    const token = "CE-" + Math.floor(Math.random() * 1000000);
    const btn = document.getElementById('submitBtn');
    
    btn.innerText = "Sending...";
    btn.disabled = true;

    // টেমপ্লেট ডাটা
    const templateParams = {
        to_email: email,      
        user_name: name,      
        user_phone: phone,    
        user_college: college,
        token_no: token       
    };

    // ২. মেইল পাঠানোর অংশ (আপনার সঠিক সার্ভিস ও টেমপ্লেট আইডি সহ)
    emailjs.send('service_zwawjf8', 'template_92vc4gs', templateParams)
        .then((response) => {
            console.log('SUCCESS!', response.status, response.text);
            
            // সাবমিট সফল হলে LocalStorage-এ ইমেইল সেভ করা
            localStorage.setItem(email, "submitted");
            
            // ফরম লুকানো এবং থ্যাঙ্ক ইউ বক্স দেখানো
            document.getElementById('page2').style.display = 'none';
            document.getElementById('successBox').classList.add('show-box');
        }, (error) => {
            console.log('FAILED...', error);
            alert("দুঃখিত! " + error.text);
            btn.innerText = "Submit";
            btn.disabled = false;
        });
});
