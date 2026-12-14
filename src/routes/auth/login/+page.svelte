<script lang="ts">
  import {
    authStore,
    registrationStore,
    saveAuthFromServer,
  } from "$stores/authStore";
  import Button from "$components/primitives/Button.svelte";
  import DialogWindow from "$components/layouts/DialogWindow.svelte";
  import PasswordInput from "$components/primitives/PasswordInput.svelte";
  import TextInput from "$components/primitives/TextInput.svelte";
  import type { SubmitFunction } from "@sveltejs/kit";
  import type { LoginData } from "$lib/ts/data/auth";
  import { AuthPath } from "$lib/ts/enums/path/auth";
  import { BasePath } from "$lib/ts/enums/path/base";
  import { ModalTypeEnum } from "$lib/ts/enums/modal";
  import { enhance } from "$app/forms";
  import { goto, invalidateAll } from "$app/navigation";

  let message: string = $state("Terminal Registration Successful");
  let show: boolean = $state(false);

  let isSubmitting = $state(false);
  let submitError = $state("");

  $effect(() => {
    if (!$registrationStore.isRegistered) {
      goto(AuthPath.register, { replaceState: true });
    } else if ($registrationStore.isRegistered && $authStore.is_authenticated) {
      goto(BasePath.base, { replaceState: true });
    }
  });

  const executePostLogin: SubmitFunction<Pick<LoginData, keyof LoginData>, { message: string }> = ({ cancel }) => {
    if (isSubmitting) {
      cancel();
      return;
    }

    isSubmitting = true;
    submitError = "";

    return async ({ result, update }) => {
      try {
        if (result.type === "success" && result.data) {
          saveAuthFromServer(result.data);
        } else if (result.type === "failure") {
          submitError = result.data?.message ?? "Login failed";
        } else {
          await update({ reset: false });
        }
      } finally {
        isSubmitting = false;
      }
    };
<<<<<<< HEAD
  }

    function onDialogRender() {
    invalidateAll();
    goto(AuthPath.base, { replaceState: true });
  }
=======
  };
>>>>>>> c271969 (refactor: update mockup data in the db json and adjust affected files)
</script>

<div class="_login_page">
  <div class="_login_container">
    <div class="_login_info">
      <article>
        <span
          class="text-primary-900 font-bold tracking-wide text-xl md:text-lg sm:text-base"
        >
          <h2>Baug CARP Benificiaries</h2>
          <h2>Multi-Purpose Coop</h2>
        </span>
        <span class="">
          <p class="text-base text-primary-700">
            {$registrationStore.branch?.name}
          </p>
          <p class="font-sm text-primary-500">
            {$registrationStore.terminal?.name}
          </p>
        </span>
      </article>
    </div>
    <div class="_login_form">
      <span class="text-white gap-y-2 tracking-wider">
        <p
          class="font-stretch-extra-expanded text-6xl md:text-5xl sm:text-3xl pb-2 font-bold skew-x-12"
        >
          Hello !
        </p>
        <p class="font-sm font-medium">Welcome, please login</p>
      </span>
      <form
        autocomplete="off"
        method="POST"
        action="?/handleLogin"
        use:enhance={executePostLogin}
        aria-busy={isSubmitting}
      >
        <TextInput
          id="username"
          name="username"
          label="Username"
          style=" w-full"
          required
        />

        <PasswordInput
          id="password"
          name="password"
          label="Password"
          style=" w-full"
          required
        />

        <Button
          label={isSubmitting ? "Logging in…" : "Login"}
          type="submit"
          variant="primary"
          isLoading={isSubmitting}
        />
      </form>
      <span class="sr-only" role="status">{isSubmitting ? "Logging in…" : ""}</span>
      {#if submitError}
        <p class="text-white" role="alert">{submitError}</p>
      {/if}
    </div>
  </div>
</div>

<DialogWindow
  title="Registration"
  bind:show
  modalType={ModalTypeEnum.INFO}
  {message}
  onSubmit={onDialogRender}
/>
