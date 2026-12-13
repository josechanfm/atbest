<template>
  <!-- Modal -->
  <div v-if="isModalOpen" class="fixed inset-0 bg-black bg-opacity-70 flex justify-center items-center z-50" @click.self="closeModal" role="dialog" aria-modal="true" aria-labelledby="modal-title">
    <div class="bg-white p-6 rounded-lg shadow-lg text-center transition-transform transform scale-95" @click.stop>
      <div class="relative">
        <qrcode-vue 
          :value="fullUrl" 
          ref="qrCode" 
          :download="false"
          :qrOptions="{ typeNumber: 0, mode: 'Byte', errorCorrectionLevel: 'H' }"
          image='/storage/images/site_logo.png'
          :imageOptions="{ hideBackgroundDots: true, imageSize: 0.4, margin: 0 }"
          :dotsOptions="{
              type: 'dots',
              color: qrCodeStyle[defaultStyle].dotColor,
              gradient: {
                type: 'linear',
                rotation: 0,
                colorStops: [
                  { offset: 0, color: '#26249a' },
                  { offset: 1, color: '#26249a' },
                ],
              },
            }"
          :backgroundOptions="{ color: '#ffffff' }"
          :cornersSquareOptions="{ type: qrCodeStyle[defaultStyle].squareType, color: qrCodeStyle[defaultStyle].squareColor }"
          :cornersDotOptions="{ type:  qrCodeStyle[defaultStyle].connerDotType, color:  qrCodeStyle[defaultStyle].connerDotColor }"
        />
      </div>
      <h3 id="modal-title" class="text-lg font-bold mt-4 text-center max-w-xs mx-auto break-words">{{ title }}</h3>
      <div class="mt-4 flex flex-wrap items-center justify-center gap-2">
        <a-button @click="copyQrCode" type="primary">
          {{ $t('copy_qrcode') }}
        </a-button>
        <a-button
          @click="copyToClipboard"
          type="primary" ghost danger
        >
          {{ $t('copy_url') }}
        </a-button>
        <a-button @click="closeModal" type="primary" ghost>Close</a-button>
      </div>
    </div>
  </div>
</template>

<script>
import QrcodeVue from 'qrcode-vue3';

export default {
  components: {
    QrcodeVue,
  },
  props: {
    fullUrl: {
      type: String,
      required: true,
    },
    title: {
      type: String,
      required: false,
      default: 'QR Code', // Default title
    },
    isModalOpen: {
      type: Boolean,
      required: true,
    },
  },
  data() {
      return {
        defaultStyle:'style1',
        qrCodeStyle:{
          'style1':{
            squareType:'square',
            squareColor: '#26249a',
            connerDotType: 'square',
            connerDotColor: '#26249a',
            dotColor: '#26249a'
          },
          'style2':{
            squareType:'square',
            squareColor: '#008000',
            connerDotType: 'dot',
            connerDotColor: '#26249a',
            dotColor: '#000000'
          }

        }
      }
  },
  methods: {
    closeModal() {
      this.$emit('update:isModalOpen', false); // Emit event to parent to close modal

    },
    async copyQrCode() {
      const img = this.$refs.qrCode?.$el?.querySelector('img');
      if (!img) {
        return;
      }
      if (!img.complete) {
        await new Promise((resolve, reject) => {
          img.onload = resolve;
          img.onerror = reject;
        });
      }

      const width = img.naturalWidth || 300;
      const height = img.naturalHeight || 300;
      const padding = 16;
      const fontSize = 20;
      const lineHeight = fontSize + 6;
      const canvas = document.createElement('canvas');
      const ctx = canvas.getContext('2d');
      ctx.font = `600 ${fontSize}px sans-serif`;
      const lines = this.wrapTitle(this.title || '', width - padding * 2, ctx);
      canvas.width = width;
      canvas.height = height + padding + lines.length * lineHeight + padding;
      ctx.fillStyle = '#ffffff';
      ctx.fillRect(0, 0, canvas.width, canvas.height);
      ctx.drawImage(img, 0, 0, width, height);
      ctx.fillStyle = '#111827';
      ctx.font = `600 ${fontSize}px sans-serif`;
      ctx.textAlign = 'center';
      ctx.textBaseline = 'top';
      lines.forEach((line, index) => {
        ctx.fillText(line, canvas.width / 2, height + padding + index * lineHeight);
      });

      const blob = await new Promise((resolve) => canvas.toBlob(resolve, 'image/png'));
      try {
        await navigator.clipboard.write([
          new ClipboardItem({ 'image/png': blob }),
        ]);
        this.$message.success(this.$t('copied_to_clipboard'));
      } catch (err) {
        const fileName = (this.title || 'qrcode').replace(/[\\/:*?"<>|]/g, '').trim() || 'qrcode';
        const link = document.createElement('a');
        link.href = URL.createObjectURL(blob);
        link.download = `${fileName}.png`;
        link.click();
        URL.revokeObjectURL(link.href);
      }
    },
    wrapTitle(title, maxWidth, ctx) {
      const lines = [];
      let line = '';
      Array.from(title).forEach((char) => {
        const next = line + char;
        if (line && ctx.measureText(next).width > maxWidth) {
          lines.push(line);
          line = char;
        } else {
          line = next;
        }
      });
      if (line) {
        lines.push(line);
      }
      return lines.length ? lines : [''];
    },
    copyToClipboard() {
      navigator.clipboard.writeText(this.fullUrl)
        .then(() => {
          this.$message.info("URL copied to clipboard!")
        })
        .catch(err => {
          console.error('Failed to copy: ', err);
        });
    },
  },
};
</script>

<style scoped>
/* Add any additional styles if needed */
</style>