# Queens Photographers

Static one-page site. Content lives in content/site.json (edit in Pages CMS), photos in media/, design in assets/qp.css and assets/qp.js.
Booking form sends through Web3Forms when content/site.json has a "web3formsKey" (the access key from web3forms.com); without one it falls back to FormSubmit and the email in content/site.json.
