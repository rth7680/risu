project('risu', 'c', license: 'EPL-1.0',
        default_options: [
            'c_std=gnu11',
            'warning_level=1',
        ])

add_global_arguments('-D_GNU_SOURCE', language: 'c')

cpu = host_machine.cpu_family()
if cpu in ['x86', 'x86_64']
  arch = 'i386'
else
  arch = cpu
endif

zlib = dependency('zlib')

conf = configuration_data()
conf.set('HAVE_ZLIB', zlib.found())
conf.set('ARCH', arch)

conf_h = configure_file(output: 'config.h', configuration: conf)

risu_src = files(
    'risu.c',
    'comms.c',
    'risu_' + arch + '.c',
    'risu_reginfo_' + arch + '.c'
)

executable('risu', risu_src + conf_h,
           dependencies: [zlib], install: true)
