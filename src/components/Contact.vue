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
        </form>

      </div>      
    </div>
  </div>
  <!-- End of Contact Section -->
</template>

<style scoped>
.uppercase-text {
  text-transform: uppercase;
  text-align: center;
  display: block;
  width: 100%;
}

/* Social Icons Styling */
.social-icon {
  color: #fff; /* White color */
  transition: color 0.3s ease;
}

.social-icon:hover {
  color: #0077b5; /* LinkedIn blue on hover */
  cursor: pointer;
}
</style>





<script setup>
import { ref } from "vue";
import { Notyf } from "notyf";
import "notyf/notyf.min.css";

const notyf = new Notyf();

const WEB3FORMS_ACCESS_KEY = "b94c1a85-8036-4fea-b8bc-3366e40a47d1";
const subject = "New message from Portfolio Contact Form";

const name = ref("");
const email = ref("");
const message = ref("");
const isLoading = ref(false);

const submitForm = async () => {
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
      }),
    });

    const result = await response.json();

    if (result.success) {
      notyf.success("Message Sent!");
      // Reset form fields
      name.value = "";
      email.value = "";
      message.value = "";
    } else {
      notyf.error(result.message || "Failed to send message");
    }
  } catch (error) {
    console.error(error);
    notyf.error("Failed to send message");
  } finally {
    isLoading.value = false;
  }
};
</script>
