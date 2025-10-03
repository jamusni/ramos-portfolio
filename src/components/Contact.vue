<template>
  <!-- Contact Section -->
  <div class="container-fluid mb-4" id="contact">
    <div class="row justify-content-center">    
      <div class="col-md-6 d-block p-5" id="contact-form">

        <h2 class="uppercase-text px-5 pt-5 mt-5">Get In Touch</h2>

        <form class="px-5" @submit.prevent="submitForm">
          <label class="form-label uppercase-text">Name</label>
          <input
            v-model="name"
            required
            type="text"
            class="form-control"
            placeholder="Juan Dela Cruz"
            autocomplete="name"
          />

          <label class="form-label mt-3 uppercase-text">Email Address</label>
          <input
            v-model="email"
            required
            type="email"
            class="form-control"
            placeholder="juandelacruz@mail.com"
            autocomplete="email"
          />

          <label class="form-label mt-3 uppercase-text">Inquiry</label>
          <textarea
            v-model="message"
            required
            class="form-control"
            rows="4"
          ></textarea>

          <!-- Button and Social Icons Container -->
          <div class="d-flex align-items-center justify-content-between mt-4 gap-4">
            <div class="social-links d-flex gap-3">
              <a
                href="https://github.com/your-username"
                target="_blank"
                rel="noopener noreferrer"
                aria-label="GitHub"
                class="social-icon"
              >
                <i class="fab fa-github fa-2x"></i>
              </a>
              <a
                href="https://linkedin.com/in/your-username"
                target="_blank"
                rel="noopener noreferrer"
                aria-label="LinkedIn"
                class="social-icon"
              >
                <i class="fab fa-linkedin fa-2x"></i>
              </a>
              <a
                href="https://gitlab.com/your-username"
                target="_blank"
                rel="noopener noreferrer"
                aria-label="GitLab"
                class="social-icon"
              >
                <i class="fab fa-gitlab fa-2x"></i>
              </a>
            </div>

            <button
              type="submit"
              class="py-3 btn btn-primary rounded-pill"
              :disabled="isLoading"
            >
              {{ isLoading ? "Sending..." : "Send" }}
            </button>
          </div>

          <!-- reCAPTCHA Widget Container UNDER the Submit Button -->
          <div class="my-3 d-flex justify-content-center" ref="recaptchaContainer"></div>
        </form>

      </div>      
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from "vue";
import { Notyf } from "notyf";
import "notyf/notyf.min.css";

const notyf = new Notyf();

const WEB3FORMS_ACCESS_KEY = "b94c1a85-8036-4fea-b8bc-3366e40a47d1";
const subject = "New message from Portfolio Contact Form";

const name = ref("");
const email = ref("");
const message = ref("");
const isLoading = ref(false);

// reCAPTCHA Configuration
const SITE_KEY = "6Ldzt9wrAAAAAI45jTBhP3yNm_72lODo3nyvrGw9";
const recaptchaContainer = ref(null);
const recaptchaWidgetId = ref(null);
const recaptchaToken = ref("");

// reCAPTCHA callbacks
function onRecaptchaSuccess(token) {
  recaptchaToken.value = token;
}

function onRecaptchaExpired() {
  recaptchaToken.value = "";
}

// Render the reCAPTCHA widget
function renderRecaptcha() {
  if (!window.grecaptcha) {
    console.error("reCAPTCHA not loaded");
    return;
  }

  recaptchaWidgetId.value = window.grecaptcha.render(recaptchaContainer.value, {
    sitekey: SITE_KEY,
    size: "normal",
    callback: onRecaptchaSuccess,
    "expired-callback": onRecaptchaExpired,
  });
}

// Reset reCAPTCHA after submit or error
function resetRecaptcha() {
  if (recaptchaWidgetId.value !== null) {
    window.grecaptcha.reset(recaptchaWidgetId.value);
    recaptchaToken.value = "";
  }
}

// Submit the form
const submitForm = async () => {
  if (!recaptchaToken.value) {
    notyf.error("Please verify that you are not a robot.");
    return;
  }

  isLoading.value = true;
  try {
    const response = await fetch("https://api.web3forms.com/submit", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        Accept: "application/json",
      },
      body: JSON.stringify({
        access_key: WEB3FORMS_ACCESS_KEY,
        subject,
        name: name.value,
        email: email.value,
        message: message.value,
        "g-recaptcha-response": recaptchaToken.value,
      }),
    });

    const result = await response.json();

    if (result.success) {
      notyf.success("Message Sent!");
      name.value = "";
      email.value = "";
      message.value = "";
    } else {
      notyf.error(result.message || "Failed to send message.");
    }
  } catch (error) {
    console.error(error);
    notyf.error("Failed to send message.");
  } finally {
    isLoading.value = false;
    resetRecaptcha();
  }
};

// Wait for grecaptcha to be ready
onMounted(() => {
  const interval = setInterval(() => {
    if (window.grecaptcha && window.grecaptcha.render) {
      renderRecaptcha();
      clearInterval(interval);
    }
  }, 100);

  onBeforeUnmount(() => {
    clearInterval(interval);
  });
});
</script>

<style scoped>
.uppercase-text {
  text-transform: uppercase;
  text-align: center;
  display: block;
  width: 100%;
}

/* Social Icons Styling */
.social-icon {
  color: #fff;
  transition: color 0.3s ease;
}

.social-icon:hover {
  color: #0077b5;
  cursor: pointer;
}
</style>
