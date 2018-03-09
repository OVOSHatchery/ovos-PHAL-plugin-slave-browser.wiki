# requirements

in requirements.sh you need to install the browser skill

`msm install https://github.com/JarbasAl/browser_service`

in requirements.txt you need the package for browser control class

`git+https://github.com/JarbasAl/mycroft_jarbas_utils`


# using the browser in the skill

`from mycroft_jarbas_utils.browser import BrowserControl`


`class SeleniumSkill(MycroftSkill):`

    `def initialize(self):`
        `# get a browser control instance`
        `self.browser = BrowserControl(self.emitter, timeout=200)  `

    `def handle_things(self, message):`
        `# start/restart webbrowser if it is open (optionally)`
        `# self.browser.start_browser()`
        `self.browser.reset_elements()`
        `url = self.browser.get_current_url()`
        `if "www.cleverbot.com" not in url:`
            `open = self.browser.open_url("www.cleverbot.com")`
            `if open is None:`
                `return False`
        `# search this element by type and name it "input"`
        `self.browser.get_element(data="stimulus", name="input", type="name")`
        `# clear element named input`
        `self.browser.clear_element("input")`
        `# send text to element named "input"`
        `self.browser.send_keys_to_element(text=message.data["utterance"], name="input", special=False)`
        `# send a key_press to element named "input"`
        `self.browser.send_keys_to_element(text="RETURN", name="input",`
                                     `special=True)`
         `# clean the used elements for this session`
        `self.browser.reset_elements()`
`    def shutdown(self):`

        `# shutdown the browser to properly remove the messagebus listeners`
        `self.browser.shutdown()`
        `self.browser = None`
        `super(SeleniumCleverbotSkill, self).shutdown()`
